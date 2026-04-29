# 盘点服务(StockTaking)开发文档

## 版本

| 修订内容 | 版本  | 作者  | 日期  |
| --- | --- | --- | --- |
| 初版  | V1.0 | tong | 2026.3.31 |

## 说明

```
1.公司级服务，管理单个公司的多个仓库的盘点相关
```

## 数据结构

```mermaid
flowchart TB
    subgraph 盘点服务数据结构
        盘点批次单头StockTakingBatch
        盘点指派单头StockTakingAssignment
        盘点明细StockTakingBatchItem
    end

    盘点批次单头StockTakingBatch --> |"1:m"| 盘点指派单头StockTakingAssignment
    盘点批次单头StockTakingBatch --> |"1:m"| 盘点明细StockTakingBatchItem
    盘点指派单头StockTakingAssignment --> |"1:m"| 盘点明细StockTakingBatchItem
```

## 盘点批次单

### 盘点批次单流程状态(I_STOCKTAKINGSTATUS)

#### 整体流程变更(初盘)

```mermaid
stateDiagram-v2
    [*] --> Inform : 人工建立

    state "取消(0)" as Cancel
    state "建立(5)" as Inform
    state "启动（81010）" as Started
    state "初盘指派（81020）" as FirstAssigning
    state "指派完成（81050）" as Assigned
    state "盘点中（81060）" as Taking
    state "初盘完成（81070）" as FirstTaked
    state "完成（999）" as Complete

    Inform --> Cancel : 删除
    Inform --> Started : 盘点启动
    Started --> Cancel: 删除

    Started --> FirstAssigning : 指派初盘人
    FirstAssigning --> Assigned : 指派确认
    FirstAssigning --> Cancel: 删除

    Assigned --> Taking : 盘点录入
    Assigned --> Cancel: 删除

    Taking --> FirstTaked : 盘点录入确认
    Taking --> Cancel: 删除

    FirstTaked --> Complete : 盘点确认
    FirstTaked --> Cancel: 删除
```

#### 复盘流程变更

```mermaid
stateDiagram-v2
    初盘完成 --> SecondAssigning : 进入复盘阶段

    state "取消(0)" as Cancel
    state "复盘指派（81030）" as SecondAssigning
    state "指派完成（81050）" as Assigned
    state "盘点中（81060）" as Taking
    state "复盘完成（81080）" as SecondTaked
    state "完成（999）" as Complete

    SecondAssigning --> Cancel
    SecondAssigning --> Assigned : 指派确认

    Assigned --> Cancel
    Assigned --> Taking : 盘点录入

    Taking --> Cancel
    Taking --> SecondTaked : 盘点录入确认

    SecondTaked --> Complete : 盘点确认
    SecondTaked --> Cancel
```

#### 终盘流程变更

```mermaid
stateDiagram-v2
    复盘完成 --> ThirdAssigning : 进入终盘阶段

    state "取消(0)" as Cancel
    state "终盘指派（81040）" as ThirdAssigning
    state "指派完成（81050）" as Assigned
    state "盘点中（81060）" as Taking
    state "终盘完成（81090）" as ThirdTaked
    state "完成（999）" as Complete

    ThirdAssigning --> Cancel
    ThirdAssigning --> Assigned : 指派确认

    Assigned --> Cancel
    Assigned --> Taking : 盘点录入

    Taking --> Cancel
    Taking --> ThirdTaked : 盘点录入确认

    ThirdTaked --> Complete : 盘点确认
    ThirdTaked --> Cancel
```

## 盘点指派单(I_STOCKTAKINGSTATUS)

```mermaid
stateDiagram-v2
    [*] --> Assigned : 指派确认
    Assigned : 指派完成（81050）
    Taking : 盘点中（81060）
    FirstTaked : 初盘完成（81070）
    SecondTaked : 复盘完成（81080）
    ThirdTaked : 终盘完成（81090）

    Assigned --> Taking : 盘点录入
    Taking --> Choice : 盘点录入确认
    
    state Choice <<choice>>
    Choice --> FirstTaked : 初盘阶段
    Choice --> SecondTaked : 复盘阶段
    Choice --> ThirdTaked : 终盘阶段
```