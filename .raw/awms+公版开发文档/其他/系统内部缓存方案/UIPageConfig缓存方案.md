# UIPageConfig缓存方案

| 修订内容 | 版本  | 作者  | 日期  |
| --- | --- | --- | --- |
| 初版  | V1.0 | tong | 2025.7.9 |
| 完善  | V1.1 | tong | 2025.7.10 |

## 说明

> 1. 区分环境，开发环境不使用缓存，每次都获取最新PageConfig

## 加载页面慢原因分析

1. 页面Redis配置读取了两次，ConfigPns+Op
2. ConfigPns读取配置后 还重新Set回Redis 给Op读取
3. 路由太多，UI-WSAgent-Op-ConfigPNS,网络传输耗时
4. 页面配置Json内容较大，未进行压缩（TODO: 过版写入时优化）
5. 资料量传输的噪点数据太多 传输的数据量翻倍

## 解决方案

1. 减少读取和回写次数
2. 减少网络传输
3. 首次获取后增加本地缓存(已有)

## 两种方案决策比较

```mermaid
graph TD
    A[配置是否需要实时更新?] -->|是| B[Controller + Redis]
    A -->|否| C[$http + 静态文件]
    B --> D[需要用户隔离?]
    D -->|是| E[每个用户独立Redis Key]
    D -->|否| F[全局Redis Key]
    C --> G[配置是否频繁变更?]
    G -->|是| H[添加版本号如config_v2.json]
    G -->|否| I[直接缓存]
```

## 静态配置文件流程图

```mermaid
sequenceDiagram
    participant UI as 页面配置
    participant File as 页面配置文件
    participant Memory as ConfigStore缓存
    participant Backend as 后端API

    UI->>File: 1. 读取配置
    alt 文件存在
        File-->>UI: 返回配置
        UI->>Memory: 2. 写入内存缓存（预热）
    else 文件不存在
        UI->>Backend: 3. 请求后端API
        Backend-->>UI: 返回配置
        UI->>Memory: 4. 写入内存缓存
    end
```

## Redis缓存直接在前端服务层读取

```mermaid
graph TD
    A[AngularJS] -->|请求页面配置| B{ConfigStore是否存在当前页面配置?开发环境默认否}
    B -->|是| C[直接使用ConfigStore缓存的配置]
    B -->|否| D[前端服务层]
    D -->|查询Redis| E[(Redis缓存)]
    E -->|返回数据| D
    D -->|直接返回并缓存到ConfigStore| A

    style A fill:#E1F5FE,stroke:#039BE5
    style B fill:#FFE082,stroke:#FFA000
    style D fill:#B3E5FC,stroke:#0288D1
    style E fill:#FFCDD2,stroke:#E53935
```

## 方案对比

| **维度** | `$http` **读取配置文件** | **前端服务层 直连 Redis** |
| --- | --- | --- |
| **适用场景** | 静态配置（如界面布局、主题） | 动态配置（如用户个性化设置、实时开关） |
| **速度** | 依赖网络，首次加载较慢 | 内存级读取，更快（同机房约 1-5ms） |
| **复杂度** | 无需额外服务，前端独立完成 | 需维护 Redis 服务，增加后端依赖 |
| **安全性** | 配置文件需暴露为静态资源 | Redis 可做权限控制，更安全 |
| **多端同步** | 需手动刷新或版本控制 | 天然实时同步 |
| **离线支持** | 可搭配 Service Worker 缓存 | 完全不可用 |
| **修改量** | 大，需要维护配置文件 | 小，前端服务层只用增加一个Api |

## 结论

**_使用第二个方案=> 直接在前端服务层读取Redis页面缓存_**

## 修改内容

### 1\. 新增AwmsUI_FF.Controllers.PageConfigController

### 2\. 修改outerstore.js

```
case "GetConfig":
    //根据event.pageName 优先从文件读取 /Content/PageConfig  2025.7.9 tong
    //const configFiles = [
    //    './Content/PageConfig/' + event.pageName + '/' + event.pageName + '-AppStore.json',
    //    './Content/PageConfig/' + event.pageName + '/' + event.pageName + '-StateDispatcher.json',
    //    './Content/PageConfig/' + event.pageName + '/' + event.pageName + '--View0.json',
    //];
    //const requests = configFiles.map(file => $http.get(file));

    //$q.all(requests)
    //    .then(function (responses) {

    //        $scope.uiSettings = responses[0].data;
    //        $scope.appConfig = responses[1].data;
    //        $scope.userPrefs = responses[2].data;

    //        console.log(event.pageName + ' read from files success!');
    //    })
    //    .catch(function (error) {
    //        console.error(event.pageName +' read from files fail => ', error);
    //    });

    //从前端服务层获取页面配置  2025.7.10 tong
    var startTime = new Date();
    $http.get('/api/PageConfig?dcNo=' + LocaleService.getUserInfo().S_COMPANYNO + '&pageName=' + event.pageName + '&lang=' + LocaleService.getUserInfo().I_LANG)
        .then(function (response) {
            var endTime = new Date();
            var timeSpent = endTime - startTime;
            console.log('Get Template Config  took: ' + timeSpent + 'ms  =>', response.data);
            if (response.data.View && Utils.isArrayGreaterZero(response.data.View.Data)) {
                response.data.View.Data.forEach(view => {
                //Button is setting hide by AuthCode, only viewType = MainView
                if (view.viewType == 'MainView') {
                    var toolbar = Utils.searchNodeForKV(view, 'children', 'typeMode', 'toolbar')[0];
                    if (toolbar && Utils.isArrayGreaterZero(toolbar.children)) {
                        toolbar.children.forEach(btn => {
                            switch (btn.authCode) {
                                case "*":
                                    break;
                                default:
                                    btn.hide = $rootScope.currentPage.S_AUTHRANGE.indexOf(btn.authCode) == -1;
                                    break;
                            }
                        })
                    }
                }

                //HardCode 300 & 310
                ['300', '310'].forEach(no => {
                    Utils.searchNodeForKV(view, 'children', 'colModeNo', no).forEach(column => {
                        column.formatString = Utils.initFormatString(column);
                    });
                }) // end of forEach 300
            }) // end of forEach View.Data
            }
            deferred.resolve(response.data);
        }, function (error) {
            console.error('Get Template Config Fail:', error);
            deferred.reject(error);
        });

     //从后端服务层获取页面配置  2025.7.10 tong
     ///Core.requestWS(pns).then(function (result) {
   // ........
```

### 3\. 修改appstore.js (首次读取缓存到ConfigStore，前期已改)

```
  case "GetConfig":
     if (ConfigStore.existsConfig(event.pageName)) {
         console.log(`GetPageConfig From LocalCache [${event.pageName}] `);
         that.setSTD(event.pageName);
         deferred.resolve(ConfigStore.getMainView(event.pageName));
     }
     else {
         OuterStore.mediate(event).then(result => {
             ConfigStore.setConfig(event.pageName, result);
             that.setSTD(event.pageName);

             //error! angularjs can't a -> b -> a, circle execute fail
             //StateDispatcher.setSTD(result.StateDispatcher.STD); 

             deferred.resolve(ConfigStore.getMainView(event.pageName));
         }, result => {
             deferred.reject(result);

         });
     }
     break;
```

## 实际修改结果对比

### 测试时间： 2025.7.10 9:50

| 商品类别 | 本机调试(服务器延时约57ms~202ms) | **台湾跳板机(延时1ms)** | 本机(服务器延时约57ms~202ms) |
| --- | --- | --- | --- |
| **修改前** 约51.2KB\*2 | 513ms | 74ms | 442ms |
| **修改后** 约51.2KB | 897ms | 31ms | 251ms |

| 托运单维护 | 本机调试(服务器延时约57ms~202ms) | **台湾跳板机(延时1ms)** | 本机(服务器延时约57ms~202ms) |
| --- | --- | --- | --- |
| **修改前** 约96KB\*2 | 1013ms | 144ms | 681ms |
| **修改后** 约96KB | 1391ms | 61ms | 307ms |

| 进货资料维护 | 本机调试(服务器延时约57ms~202ms) | **台湾跳板机(延时1ms)** | 本机(服务器延时约57ms~202ms) |
| --- | --- | --- | --- |
| **修改前** 155KB\*2 | 1134ms | 223ms | 1265ms |
| **修改后** 约155KB | 1508ms | 83ms | 857ms |