# 出货服务(SalesOBnd)开发文档

## 版本

| 修订内容 | 版本  | 作者  | 日期  |
| --- | --- | --- | --- |
| 初版  | V1.0 | tong | 2025.3.24 |
| 增加截单补货单流程状态图 | V1.1 | tong | 2025.4.7 |

## 说明

```
1.公司级服务，管理单个公司的多个仓库的出货订单和出货
```

## 数据结构

```mermaid
flowchart TD
    subgraph 出货订单数据结构
        Erp出货订单单头ErpSalesOrder
        WMS出货订单单头SalesOrder
        出货订单明细SalesOrderItem
    end
    Erp出货订单单头ErpSalesOrder -->|1:m| 出货订单明细SalesOrderItem
    Erp出货订单单头ErpSalesOrder -->|1:m| WMS出货订单单头SalesOrder
    WMS出货订单单头SalesOrder -->|1:m| 出货订单明细SalesOrderItem

   subgraph 截单批次数据结构
        截单批次OBndBatch
    end
   subgraph 物流出货单数据结构
        物流出货单单头OBndOrder
        物流出货单明细OBndOrderItem
    end
  物流出货单单头OBndOrder -->|1:m| 物流出货单明细OBndOrderItem

   subgraph 截单补货单数据结构
        截单补货单单头OBndSupplement
        截单补货单明细OBndSupplementItem
    end
  截单补货单单头OBndSupplement -->|1:m| 截单补货单明细OBndSupplementItem

   subgraph 一般拣货单数据结构
        一般拣货单单头OBndPick
        一般拣货单明细OBndPickItem
    end
  一般拣货单单头OBndPick -->|1:m| 一般拣货单明细OBndPickItem

  截单批次OBndBatch  -->|1:m| 物流出货单单头OBndOrder
截单批次OBndBatch  -->|1:m| 截单补货单单头OBndSupplement
物流出货单单头OBndOrder  -->|1:m| 一般拣货单单头OBndPick

    subgraph 播种单数据结构
        播种单单头OBndSeed
        播种单明细OBndSeedItem
    end
  播种单单头OBndSeed -->|1:m| 播种单明细OBndSeedItem
```

## 出货订单

### 出货订单单头流程状态(I_SALESORDERHEADSTATUS)

> 通知、无库存、库存不足、基础资料不符都可参与截单

```mermaid
stateDiagram-v2
    title 截单
    [*] --> Inform : ERP订单转入或人工建单或Excel导入

    state "取消(0)" as Cancel
    state "通知(5)" as Inform
    state "基本资料不符（41005）" as BasicDataNotReady
    state "无库存（41010）" as ZeroStock
    state "库存不足（41020）" as NotEnough
    state "取号失败（41025）" as ShipperAPIFail
    state "处理中（41040）" as Processing
    state "待检验（41045）" as WaitCheck
    state "检验中（41050）" as Checking
    state "待出货（41060）" as WaitShip
    state "停出（41070）" as StopOut
    state "已出货（41090）" as Complete

    Inform --> Cancel: ERP取消或人工删除
   Inform --> ShipperAPIFail: 包件取号(暂无)
    Inform --> c: 截单

    state c <<choice>>
    c --> ZeroStock: 库存为0
    c --> NotEnough: 整单不出且部分库存不足
    c --> Processing: 有库存
     c --> BasicDataNotReady: 基本资料不符

    Processing --> Inform: 截单还原

    Processing --> WaitCheck: 全部拣货完成(B2C)
    WaitCheck --> Checking: 启动检验(B2C)
 Processing --> WaitShip: 全部检验完成(B2B)
    Checking--> WaitShip: 全部检验完成(B2C)
    WaitShip --> Complete: 出货确认
    Processing --> StopOut: 全部拣0或停出
    Checking --> StopOut: 全部验0或停出
```

```mermaid
stateDiagram-v2
    title 试算
    [*] --> Inform : ERP订单转入或人工建单或Excel导入

    state "取消(0)" as Cancel
    state "通知(5)" as Inform
    state "基本资料不符（41005）" as BasicDataNotReady
    state "无库存（41010）" as ZeroStock
    state "库存不足（41020）" as NotEnough
    state "取号失败（41025）" as ShipperAPIFail
    state "已试算（41030）" as TryCutOrder
    state "已确认（41035）" as ConfirmCutOrder
    state "处理中（41040）" as Processing
    state "待检验（41045）" as WaitCheck
    state "检验中（41050）" as Checking
    state "待出货（41060）" as WaitShip
    state "停出（41070）" as StopOut
    state "已出货（41090）" as Complete

    Inform --> Cancel: ERP取消或人工删除
  Inform --> ShipperAPIFail: 包件取号(暂无)


    Processing --> Inform: 截单还原

    Inform --> d: 试算
    state d <<choice>>
    d --> BasicDataNotReady: 基本资料不符
    d --> ZeroStock: 库存为0
    d --> NotEnough: 整单不出且部分库存不足
    d --> TryCutOrder: 试算完成有库存

    TryCutOrder --> ConfirmCutOrder: 试算确认
    ConfirmCutOrder  --> Processing: 截单


    Processing --> WaitCheck: 全部拣货完成(B2C)
    WaitCheck --> Checking: 启动检验(B2C)
 WaitCheck --> WaitShip: 全部检验完成(B2B)
    Processing --> WaitShip: 全部检验完成
    WaitShip --> Complete: 出货确认
    Processing --> StopOut: 全部拣0或停出
    Checking --> StopOut: 全部验0或停出
```

### 出货订单明细流程状态(I_SALESORDERITEMSTATUS)

```mermaid
stateDiagram-v2
    [*] --> Inform : ERP订单转入或人工建单或Excel导入

    state "通知(5)" as Inform
    state "库存不足（41020）" as NotEnough
    state "处理中（41040）" as Processing
    state "完成（41090）" as Complete

    Inform --> c: 截单

    state c <<choice>>
    c --> NotEnough: 部分有货(整单不出)或无库存
    c --> Processing: 库存足够或部分有货(部分出货)

    Processing --> Inform: 截单还原
    Processing --> Complete: 全部出货
```

## 物流出货单(I_OUTBOUNDHEADSTATUS)

```mermaid
stateDiagram-v2
    [*] --> WaitPick: 截单

    state "取消(0)" as Cancel
    state "待拣货(43020)" as WaitPick
    state "拣货中（43030）" as Picking
    state "待检验（43040）" as WaitQc
    state "停出（43060）" as StopOut
   state "检验中（43050）" as Qcing
    state "待出货（43070）" as QcDone
    state "已出货（43090）" as Shipped

    WaitPick --> Cancel: 截单还原
    WaitPick--> Picking: 开始拣货
    Picking--> StopOut: 全部拣0或停出
Picking--> WaitQc: 拣货确认
 WaitQc--> Qcing: 检验第一笔
 Qcing--> QcDone: 全部检验完
WaitQc--> QcDone: 整批检验
    QcDone--> Shipped:出货确认
 Qcing--> WaitQc:重验
```

## 截单补货单

### 截单补货单单头状态(I_SUPPLEMENTHEADSTATUS)

```mermaid
stateDiagram-v2
    [*] --> Inform : 截单

    state "取消(0)" as Cancel
    state "通知(5)" as Inform
    state "补货中（43015）" as Supplementing
    state "完成（999）" as Complete
    state "结案（43018）" as Close

    Inform --> Cancel: 截单还原
    Inform --> Supplementing: RF移出或WMS修改调整量
    Inform --> Close: 结案(需已启动)
Supplementing--> Close: 结案
 Inform --> Complete: WMS确认
    Supplementing--> Complete: WMS确认或RF全部移入完成
```

### 截单补货单明细状态(I_SUPPLEMENTITEMSTATUS)

```mermaid
stateDiagram-v2
    [*] --> Inform : 截单

    state "取消(0)" as Cancel
    state "通知(5)" as Inform
    state "移出完成（43014）" as MoveOut
    state "完成（999）" as Complete
    state "结案（43018）" as Close

    Inform --> Cancel: 截单还原
    Inform --> MoveOut: RF移出
    Inform --> Close: 结案
    MoveOut--> Complete: RF移入
 Inform --> Complete: wmsConfirm
```

## 拣货单1(少货取消有播种有补货)

## 拣货单2(少货取消有播种无补货)

## 拣货单3(少货取消无播种有补货)

### 拣货单头状态(I_PICKHEADSTATUS)

```mermaid
stateDiagram-v2
    title 无播种有补货
   

    state "取消(0)" as Cancel
    state "待补货(43010)" as WaitSupplement
    state "待拣货(43020)" as WaitPick
    state "拣货中（43030）" as Picking
    state "待检验（43040）" as WaitQc
    state "检验中（43050）" as Qcing
    state "停出（43060）" as StopOut
    state "完成（43070）" as QcDone

    [*] --> WaitPick: 截单无需补货
    [*]--> WaitSupplement:截单后需补货
    WaitSupplement--> Cancel: 截单还原
    WaitPick--> Cancel: 截单还原
    WaitSupplement--> WaitPick:商品补货完成
    WaitSupplement--> Picking:商品补货完成(边补边拣)
    WaitPick--> Picking: wms修改拣货量或其他设备开始拣货
    Picking--> WaitQc: 全部拣完或人工结案
    WaitQc--> Qcing: 开始检验
    Qcing--> QcDone: 检验确认
    Picking--> StopOut: 全部拣0且询问后人工确认停出
```

## 拣货单4(少货取消无播种无补货)

### 拣货单检验进度状态(I_QCSTATUS)

```mermaid
stateDiagram-v2
    title 检验进度
    state "待检验（0）" as WaitQc
    state "检验中（1）" as Qcing
    state "已检验（2）" as QcDone
state "停出（3）" as Stop
state "无需检验（4）" as NotNeedQC

    [*] --> WaitQc: 截单完
    WaitQc--> Qcing: 检验完第一笔
    Qcing--> QcDone: 检验确认
 Qcing--> WaitQc: 重验
 WaitQc--> NotNeedQC: 无需检验拣货确认

 WaitQc--> Stop: 检验停出
Qcing--> Stop: 检验停出
QcDone--> Stop: 检验停出
```

### 拣货单头状态(I_PICKHEADSTATUS)

```mermaid
stateDiagram-v2
    title 无播种无补货
   

    state "取消(0)" as Cancel
    state "待拣货(43020)" as WaitPick
    state "拣货中（43030）" as Picking
    state "完成（43040）" as WaitQc
    state "停出（43060）" as StopOut

    [*] --> WaitPick: 截单无需补货
    WaitPick--> Cancel: 截单还原或拣货确认（全拣0）
    WaitPick--> Picking: wms修改调整量或其他设备开始拣货
    Picking--> WaitQc: 全部拣完或人工结案
    Picking--> StopOut: 全部拣0且询问后人工确认停出
    Cancel--> StopOut: 多拣货单全部拣0且最后一笔询问后人工确认停出后回更
 Picking--> WaitPick: 清空调整量
```

### 拣货单明细状态(I_PICKITEMSTATUS)

```mermaid
stateDiagram-v2
    title 无播种无补货
   

    state "取消(0)" as Cancel
    state "待拣货(43020)" as WaitPick
    state "拣货中（43030）" as Picking
    state "停出（43060）" as StopOut
    state "完成（43040）" as PickDone
    state "结案（43045）" as Close

    [*] --> WaitPick: 截单无需补货
    WaitPick--> Cancel: 截单还原或拣货确认（全拣0）
    WaitPick--> Picking: wms修改调整量或其他设备开始拣货
Picking--> WaitPick: 清空调整量
    Picking--> PickDone: 拣货确认或人工结案
    Picking--> StopOut: 全部拣0且询问后人工确认停出
    Cancel--> StopOut: 多拣货单全部拣0且最后一笔询问后人工确认停出后回更
  PickDone--> StopOut: 最后一笔拣货确认且全部拣0且询问后人工确认停出
 WaitPick--> Close: wms结案
```

## 播种通知单

### 播种通知单头状态(I_SEEDSTATUS)

```mermaid
stateDiagram-v2
    [*] --> WaitProcess : 验收确认-加工越库
    [*] --> Inform : 验收确认-非加工越库
    [*] --> Inform : 汇总生成
    [*] --> Inform : 播种到货

    state "取消(0)" as Cancel
    state "待加工(50005)" as WaitProcess
    state "通知(50010)" as Inform
    state "已到货（50020）" as Arrival
    state "播种中（50025）" as Seeding
    state "结案（50027）" as Close
    state "完成（50030）" as Complete

    WaitProcess --> Inform: 加工完成
    Inform --> Cancel: 验收还原或汇总删除
    Inform --> Arrival: 播种到货
    Arrival --> Seeding: 开始播种
    Seeding --> Close: 人工结案
    Seeding--> Complete: 播种全部完成
```

### 播种通知单明细状态(I_SEEDSTATUS)

```mermaid
stateDiagram-v2
    [*] --> Inform : 播种单生成
    state "取消(0)" as Cancel
    state "通知(50010)" as Inform
    state "播种中（50025）" as Seeding
    state "结案（50027）" as Close
    state "完成（50030）" as Complete

    Inform --> Cancel: 播种单删除
    Inform --> Seeding: 当前明细开始播种
    Seeding --> Close: 人工结案
    Seeding--> Complete: 当前明细播种完成
```

## 内部服务接口

### 播种单生成-进货验收

- Topic：`SalesOBndService_Seed`
- TokenType:`1366`
- Memo: `进货验收(或明细入账情景时)后越库配货数据生成播种单`
- RequestData:

```json
[
 {
  "S_OWNERNO": "货主",
  "S_BILLNO":"进货验收单号",
   "S_PRODUCTNO": "商品編號",
  "I_NEEDPROCESS": "是否加工 =>0/1", 
  "S_PALLETNO": "栈板編號(如果是商品栈板验收)",
   "ItemSet": [
    {
      "S_CUSTOMERNO": "客户编号",
    "N_CUSTOMERNAME": "客户名称",
    "L_QTY": "总配货量",
   "DetailSet": [
     {
        "S_ATTNO": "库存属性编号",
      "S_BATCH": "批号",
     "D_PRESDATE": "效期",
      "I_PRODUCTSTATUS": "商品状态",
      "L_QTY": "配货量"
    } ]
  }
   ]
 }
]
```

- ResponseData: **_无需返回_**

### 播种单生成取消-进货验收还原

- Topic：`SalesOBndService_Seed`
- TokenType:`1396`
- Memo: `进货验收还原后取消生成的播种单`
- RequestData:

```json
[
 {
  "S_OWNERNO": "货主",
  "S_BILLNO":"进货验收单号"
 }
]
```

- ResponseData: **_无需返回_**