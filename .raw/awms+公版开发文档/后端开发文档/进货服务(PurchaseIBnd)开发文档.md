# 进货服务(PurchaseIBnd)开发文档

## 版本

| 修订内容 | 版本  | 作者  | 日期  |
| --- | --- | --- | --- |
| 初版  | V1.0 | tong | 2025.3.26 |
| 添加预分表 | V1.1 | tong | 2025.4.3 |
| 增加排程 | V1.2 | tong | 2025.4.11 |

## 说明

```
1. 公司级服务，管理单个公司的多个仓库的进货(含订单、预分表)
2. 库存型进货: 供應商到貨後經由WMS/RF驗收後，進行傳統倉/立庫上架作業
3. 越库型进货: 供應商到貨後經由WMS/RF驗收後，進行人工分播、出貨作業
```

## 数据结构

```mermaid
flowchart TD
    subgraph 进货订单数据结构
        进货订单单头PurchaseOrder
        进货订单明细PurchaseOrderItem
        预分表单头PurchasePreAllot
        预分表明细PurchasePreAllotItem
    end

    进货订单单头PurchaseOrder -->|1:m| 进货订单明细PurchaseOrderItem
    预分表单头PurchasePreAllot -->|1:m| 预分表明细PurchasePreAllotItem
```

## 进货订单

### 进货订单单头流程状态(I_PURCHASEORDERSTATUS)

```mermaid
stateDiagram-v2
    [*] --> Inform : ERP订单转入或人工建单

    state "取消(0)" as Cancel
    state "通知(5)" as Inform
    state "部分到货（310）" as PartialArrival
    state "完成（999）" as Complete
    state "结案（315）" as Close
    state "日结取消（998）" as DayEnd

    Inform --> Cancel: ERP取消或人工删除或重复转入取消
    Inform --> PartialArrival: 第一次验收时
    Inform --> DayEnd: 排程取消
    PartialArrival--> Complete: 验收确认且明细全部完成时
    PartialArrival--> Close: 结案
    PartialArrival--> Inform : 验收还原（数量抵消）
```

### 进货订单明细流程状态(I_PURCHASEORDERSTATUS)

```mermaid
stateDiagram-v2
    [*] --> Inform : ERP订单转入或人工建单

    state "取消(0)" as Cancel
    state "通知(5)" as Inform
    state "部分到货（310）" as PartialArrival
    state "完成（999）" as Complete

    Inform --> Cancel: ERP取消或人工删除
    Inform --> PartialArrival: 明细入账或验收确认且未验满
    PartialArrival--> Complete: 明细入账或验收确认且验满
    PartialArrival--> Inform : 验收还原或（数量抵消）
```

## 进货预分单(内部使用)

### 进货预分单单头流程状态(I_PURCHASEPREALLOTSTATUS)

```mermaid
stateDiagram-v2
    [*] --> Inform : ERP订单转入或Excel导入

    state "取消(0)" as Cancel
    state "通知(5)" as Inform
    state "到货（310）" as Arrival
    state "完成（999）" as Complete

    Inform --> Cancel: ERP取消或Excel汇入
    Inform --> Arrival: 验收确认或到货作业确认时
    Arrival--> Complete: 全部播种完成时
```

## 进货验收单

### 进货验收单单头流程状态(I_PURCHASEEXAMINESTATUS)

```mermaid
stateDiagram-v2
    [*] --> Inform : 码头报到
    [*] --> Checking: 无码头报到时验收保存


    state "待验收(5)" as Inform
    state "验收中（355）" as Checking
    state "完成（999）" as Complete
    state "未上架（361）" as 361
    state "上架中（365）" as 365
    state "已上架（999）" as 999
  
    Inform --> Checking: 验收一笔后
    Checking--> Complete: 验收确认
    Complete--> 361: 以下上架功能动态显示
    361--> 365: 上架一笔明细
    365--> 999: 验收明细全部上架且验收单完成
 Checking--> 361:明细入账时
```

## 进货栈板单

### 进货栈板单单头流程状态(I_PURCHASEPALLETSTATUS)

```mermaid
stateDiagram-v2
    [*] --> Inform : 报表打印 或容器绑定



    state "建立(5)" as Inform
    state "验收中（355）" as Checking
    state "待上架（361）" as 361
    state "已上架（999）" as 999
  
    Inform --> Checking: 验收一笔明细
    Checking--> 361: 栈板确认
    361--> 999: 栈板明细全部上架
```

## 内部排程

### 日清日结

#### 说明

當「系統日期」>「單據有效日期」日清日結會自動將狀態不為〝完成〞的單據改為〝结案〝

如果有预分表，预分表同时也要改为〝结案〝

#### 排程时间

默认：00：00~00:11

## 内部服务接口