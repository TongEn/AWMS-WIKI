# 加工服务(Process)开发文档

## 版本

| 修订内容 | 版本  | 作者  | 日期  |
| --- | --- | --- | --- |
| 初版  | V1.0 | tong | 2025.12.11 |
| 增加加工批次相关 | V1.1 | tong | 2025.12.17 |

## 说明

```
1.公司级服务，管理单个公司的多个仓库的加工相关
```

## 数据结构

```mermaid
flowchart TD
  subgraph BOM数据结构
        组合商品ProcessBOM
    end
    subgraph 加工单数据结构
        加工单ProcessOrder
    end
    subgraph 加工批次单数据结构
        加工批次单ProcessBatch
    end
  组合商品ProcessBOM -->|1:m| 加工单ProcessOrder
    加工单ProcessOrder -->|1:m| 加工批次单ProcessBatch
```

## 加工单

### 加工单流程状态(I_PROCESSORDERSTATUS)

```mermaid
stateDiagram-v2
    [*] --> Inform : ERP转入或人工建单
    [*] --> Processing: 进货验收确认


    state "取消(81000)" as Cancel
    state "通知(81005)" as Inform
    state "确认（81010）" as Confirm
    state "处理中（81020）" as Processing
    state "结案（81080）" as Close
    state "完成（81090）" as Complete

    Inform --> Cancel: ERP取消或人工删除
    Confirm--> Cancel: ERP取消或人工删除
    Processing--> Cancel: 进货验收还原
    Inform --> Confirm: 加工单确认

    Confirm--> Processing: 截单
  Processing--> Confirm: 截单还原



    Processing--> Complete: 全部验收完成
    Processing--> Close: 人工结案(分批情景)
```

## 加工批次单

### 加工批次单流程状态(I_PROCESSBATCHSTATUS)

#### 不分批加工情景

```mermaid
stateDiagram-v2
    title 不分批加工情景

    [*] --> Inform : 加工单确认
    [*] --> Processing: 进货验收确认进立库
    [*] --> WaitCheck: 进货验收确认不进立库

    state "取消(82000)" as Cancel
    state "通知(82005)" as Inform
    state "库存不足(82010）" as NotEnough
    state "处理中（82020）" as Processing
    state "拣货中（82030）" as Picking
    state "已拣货（82040）" as WaitCheck
    state "验收中（82050）" as Checking
    state "结案（82080）" as Close
    state "完成（82090）" as Complete

    Inform --> Cancel:加工单删除
    NotEnough--> Cancel:加工单删除
    Processing--> Cancel: 进货验收还原
    WaitCheck--> Cancel: 进货验收还原
    Inform --> NotEnough: 截单库存不足
    Inform --> Processing: 截单
    NotEnough--> Processing: 截单
    Processing--> Inform : 截单还原
    Processing--> Picking: 加工拣货修改或立库叫料
    Picking--> WaitCheck: 加工拣货完成
    WaitCheck--> Checking: 启动加工验收

    Checking--> Complete: 加工验收确认
    Picking--> Close: 全部拣0
    WaitCheck--> Close: 人工结案
    Checking--> Close: 人工结案
```

#### 分批加工情景

```mermaid
stateDiagram-v2
    title 分批加工情景

    [*] --> Inform : 人工新增

    state "取消(82000)" as Cancel
    state "通知(82005)" as Inform
    state "库存不足(82010）" as NotEnough
    state "处理中（82020）" as Processing
    state "拣货中（82030）" as Picking
    state "已拣货（82040）" as WaitCheck
    state "验收中（82050）" as Checking
    state "结案（82080）" as Close
    state "完成（82090）" as Complete

    Inform --> Cancel:人工删除
    NotEnough--> Cancel:人工删除
    Inform --> NotEnough: 截单库存不足
    Inform --> Processing: 截单
    NotEnough--> Processing: 截单
    Processing--> Inform : 截单还原
    Processing--> Picking: 加工拣货修改或立库叫料
    Picking--> WaitCheck: 加工拣货完成
    WaitCheck--> Checking: 启动加工验收

    Checking--> Complete: 加工验收确认
    Picking--> Close: 全部拣0
    WaitCheck--> Close: 人工结案
    Checking--> Close: 人工结案
```

## 内部服务接口

### 加工单生成-进货验收

- Topic：`ProcessService_ProcessOrder`
- TokenType:`8000`
- Memo: `进货验收(或明细入账情景时)后加工数据生成加工单`
- RequestData:

```json
[
 {
  "S_OWNERNO": "货主",
  "S_BILLNO":"进货验收单号",
   "ItemSet": [
    {
     "S_PRODUCTNO": "商品編號",
    "L_QTY": "加工量",
      "S_ATTNO": "库存属性编号",
   "S_BATCH": "批号",
   "D_PRESDATE": "效期",
   "I_PRODUCTSTATUS": "商品状态",
      "S_BUSINESSUNITNO": "事业单位"
  }
   ]
 }
]
```

- ResponseData: **_无需返回_**