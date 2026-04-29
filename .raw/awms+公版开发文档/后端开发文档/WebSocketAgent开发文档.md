# WebSocketAgent开发文档

| 修订内容 | 版本  | 作者  | 日期  |
| --- | --- | --- | --- |
| 初版  | V1.0 | tong | 2025.11.14 |

## 说明

```
- 前端与后端微服务之间的实时通信桥梁，采用 Channel<(socket, message)> 与工作线程池进行并发处理；根据队列压力自动扩容到 CPU×4。
- 整体基于 Akka.Actor 的“PNS（Petri Net Supervisor）+ VM + Visitor”架构，通过外部配置驱动状态机与组件绑定，支持可插拔的处理流程。
- 集成 Zipkin 链路追踪、Redis (Stream/PubSub) 作为消息总线与缓存，具备弹性工作线程、统一错误处理与可观测性。
- 集成前端锁单请求
- 集成前端Excel导入定义请求
```

## 消息处理模式

- 常规模式：解析 Tokens\[0\].TokenType 与 WebData ，统一走 SendRequestAsync ，支持数据前后置转换、Zipkin标注、缓存命中与外部服务调用。
- Raw 模式：配置 UseRawRequestTokenTypes:TokenTypes 的 TokenType 走 SendRawRequest ，直接发布到 Redis Stream，轮询回包后回送。
- 导入模式：存在 Excel2JsonMap:{TokenType} 时视为导入，把 Base64 Excel 转为 JSON（可定制 IExcelParser ），再走统一请求路径。

## 内部服务接口

### 客户端广播

- 说明:`作业过程中的需要广播到客户端的请求`
- Topic：`UiWebSocket_BroadCast`
- TokenType:`3201`
- CommonRequestData:

```json
 {
   "EventName": "事件名",  
   "EventTime": "事件时间",
   "Data": { ... }  //具体事件 具体定义
 }
```

- 货主进货验收开始和结束的RequestData:

```json
 {
   "EventName": "InboundExamine",  
   "EventTime": "事件时间",
   "Data": { 
    "S_DCNO":"仓库编号"，
    "S_OWNERNO":"货主编号"，
    "I_FLAG":"<=0:结束验收 >=1:正在验收"，
   }  
 }
```

### 按人员解锁全部锁单(UI关闭功能时)

- TargetPNS: `UiWebSocket`
- Topic：`UiWebSocket_ReleaseLock`
- TokenType:`3203`
- Memo:`优先按S_ID解锁，没有传入S_ID时按此方式解锁`
- RequestData:

```json
  {
    "Static.S_DCNO": "仓库编号",
    "Static.S_ENGNAME": "功能名",
    "Static.S_EMPLOYEENO": "当前操作人员"
  }
```

- ResponseData: 無回傳內容（只有code:0(失敗)/1(成功))