# 退货服务(ReturnIBnd)开发文档

## 版本

| 修订内容 | 版本  | 作者  | 日期  |
| --- | --- | --- | --- |
| 初版  | V1.0 | tong | 2026.3.2 |

## 说明

```
1.公司级服务，管理单个公司的多个仓库的退货相关
```

## 数据结构

```mermaid
flowchart TD
    subgraph 退货服务数据结构
        退货订单ReturnOrder
        退货订单明细ReturnOrderItem
        退货验收单ReturnExamineOrder
        退货验收单明细ReturnExamineOrderItem
        退货上架单ReturnUploadOrder
        退货上架单明细ReturnUploadOrderItem
        退厂单ReturnToSupplier
        退厂单明细ReturnToSupplierItem
        退厂单拣货明细ReturnToSupplierPickItem
    end

    退货订单ReturnOrder -->|1:m| 退货订单明细ReturnOrderItem
    退货订单ReturnOrder  -->|1:m| 退货验收单ReturnExamineOrder
    退货验收单ReturnExamineOrder -->|1:m| 退货上架单ReturnUploadOrder
    退货验收单ReturnExamineOrder -->|1:m| 退货验收单明细ReturnExamineOrderItem
    退货上架单ReturnUploadOrder -->|1:m| 退货上架单明细ReturnUploadOrderItem
    退厂单ReturnToSupplier -->|1:m| 退厂单明细ReturnToSupplierItem
    退厂单ReturnToSupplier -->|1:m| 退厂单拣货明细ReturnToSupplierPickItem
```

## 退厂单

### 退厂单单头流程状态(I_RETURNTOSUPPLIERSTATUS)

```mermaid
stateDiagram-v2
    [*] --> Inform : 人工建立或系统转入

    state "取消(0)" as Cancel
    state "通知(5)" as Inform
    state "确认（645）" as Confirm
    state "完成（999）" as Complete
    state "储位指派（640）" as Assigned

    Inform --> Cancel: 人工删除或Erp接口取消
    Inform --> Assigned: 人工指派完成或自动指派
    Assigned--> Confirm: 确认
 Confirm--> Complete: 出货
  Assigned--> Cancel: 人工删除或Erp接口取消
```

## 退货订单

### 退货订单单头流程状态(I_RETURNORDERSTATUS)

```mermaid
stateDiagram-v2
    [*] --> Inform : 人工建单

    state "取消(0)" as Cancel
    state "通知(5)" as Inform
    state "部分到货（310）" as PartialArrival
    state "结案（315）" as Close
    state "完成（999）" as Complete

    Inform --> Cancel: 人工删除或重复转入取消
    Inform --> PartialArrival: 第一次验收时
    PartialArrival--> Complete: 验收确认且明细全部完成时
    PartialArrival--> Close: 结案
    PartialArrival--> Inform : 验收还原（数量抵消）
```

### 退货订单明细流程状态(I_RETURNORDERSTATUS)

```mermaid
stateDiagram-v2
    [*] --> Inform : ERP订单转入或人工建单

    state "取消(0)" as Cancel
    state "通知(5)" as Inform
    state "部分到货（310）" as PartialArrival
    state "完成（999）" as Complete

    Inform --> Cancel: ERP取消或人工删除
    Inform --> PartialArrival: 验收确认且未验满
    PartialArrival--> Complete: 验收确认且验满
    PartialArrival--> Inform : 验收还原或（数量抵消）
```

## 退货验收单

### 退货验收单单头流程状态(I_PURCHASEEXAMINESTATUS)

```mermaid
stateDiagram-v2

    state "未验收（5）" as 5
    state "验收中（355）" as Checking
    state "完成（999）" as Complete
    state "未上架（361）" as 361
    state "上架中（365）" as 365
    state "已上架（999）" as 999
  
   [*] --> 5: B2C 报道后
    [*] --> Checking: B2B 验收一笔后
    Checking--> Complete: 验收确认
    5--> Checking: 验收一笔后

    Complete--> 361: 以下上架功能动态显示
    361--> 365: 上架一笔明细
    365--> 999: 验收明细全部上架且验收单完成
     Complete --> 999: 銷退分流設定為銷退暫存處理设定为Y
```