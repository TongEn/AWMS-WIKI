# 调整服务(Misc)开发文档

| 修订内容 | 版本  | 作者  | 日期  |
| --- | --- | --- | --- |
| 初版  | V1.0 | tong | 2025.11.7 |

## 说明

```
1.公司级服务，管理单个公司的多个仓库的储位调整单、属性调整单、杂收单、杂发单、报废单、杂收发类型
```

## 数据结构

```mermaid
flowchart TD
    subgraph 调整服务数据结构
        杂收发类型MiscInOutType
        杂发单MiscIssueOut
        杂发单明细MiscIssueOutItem
        杂发单拣货明细MiscIssueOutPickItem
         杂收单MiscIssueIn
        杂收单明细MiscIssueInItem
杂收单上架明细MiscIssueInUploadItem
        储位调整单LocationAdjustment
        储位调整单明细LocationAdjustmentItem
       报废单ScrapOrder
        报废单明细ScrapOrderItem
      一般补货单RegularReplenishment
        一般补货单明细RegularReplenishmentItem
    end
 一般补货单RegularReplenishment -->|1:m| 一般补货单明细RegularReplenishmentItem
报废单ScrapOrder -->|1:m| 报废单明细ScrapOrderItem
  储位调整单LocationAdjustment -->|1:m| 储位调整单明细LocationAdjustmentItem
   杂收单MiscIssueIn -->|1:m| 杂收单明细MiscIssueInItem
杂收单MiscIssueIn -->|1:m| 杂收单上架明细MiscIssueInUploadItem
杂收单明细MiscIssueInItem -->|1:m| 杂收单上架明细MiscIssueInUploadItem
杂发单MiscIssueOut -->|1:m| 杂发单明细MiscIssueOutItem
杂发单明细MiscIssueOutItem -->|1:m| 杂发单拣货明细MiscIssueOutPickItem
杂发单MiscIssueOut -->|1:m| 杂发单拣货明细MiscIssueOutPickItem
```

## 杂收单流程变更(I_MISCISSUEINSTATUS)

```mermaid
stateDiagram-v2
    [*] --> Inform : 人工建立或系统转入或Excel汇入

    state "取消(0)" as Cancel
    state "通知(5)" as Inform
    state "确认（715）" as Confirm
    state "完成（999）" as Complete
    state "储位指派（710）" as Assigned

    Inform --> Cancel: 人工删除或Erp接口取消
    Inform --> Assigned: 人工指派或自动指派
    Assigned--> Confirm: 确认
 Confirm--> Complete: 出货
  Assigned--> Cancel: 人工删除或Erp接口取消
 Assigned--> Inform :   最高权限修改
```

## 杂发单流程变更(I_MISCISSUEOUTSTATUS)

```mermaid
stateDiagram-v2
    [*] --> Inform : 人工建立或系统转入或Excel汇入

    state "取消(0)" as Cancel
    state "通知(5)" as Inform
    state "确认（715）" as Confirm
    state "完成（999）" as Complete
    state "储位指派（710）" as Assigned

    Inform --> Cancel: 人工删除或Erp接口取消
    Inform --> Assigned: 人工指派
    Assigned--> Confirm: 确认
 Confirm--> Complete: 完毕
  Assigned--> Cancel: 最高权限人删除或Erp接口取消
```

## 报废单流程变更(I_MISCHEADSTATUS)

```mermaid
stateDiagram-v2
    [*] --> Inform : 人工建立或erp转入

    state "取消(0)" as Cancel
    state "通知(5)" as Inform
    state "确认（715）" as Confirm
    state "完成（999）" as Complete

    Inform --> Cancel: 人工删除或erp取消
    Inform --> Confirm: 确认
 Confirm--> Complete: 完毕
```

## 内部服务接口

### 出货检验确认时少货

- 说明:`以出货订单检验确认时少验部分调到差错区(亏)`
- Topic：`MiscService_LocationAdjustment`
- TokenType:`0000`
- Memo: `差错区储位需要预先配好`
- RequestData:

```json
{
    "Owner": {
            "S_PARTYNO": "货主编号",
            "N_PARTYNAME": "货主名称"
        }
    "S_ERPNO": "来源单号",
    "N_MEMO": "备注",
    "ItemSet":[{
     "TObject":{
              "S_TOBJECTID": "商品ID",
              "S_TOBJECTNO": "商品编号",
              "N_TOBJECTNAME": "商品名称",
              "N_TOBJECTUNIT": "单位"
     }
          "S_OUTSPACENO": "出货暂存区储位",
          "S_ATTNO": "库存属性",
          "S_BATCH": "批号",
          "D_PRESDATE": "效期",
          "I_PRODUCTSTATUS": "商品状态",
          "S_BUSINESSUNITNO": "事业单位",
          "L_QTY": "调整量=实际揀貨量-实际檢驗量"
    }]
}
```

### 出货检验停出

- 说明:`检验整单停出`
- Topic：`MiscService_LocationAdjustment`
- TokenType:`0000`
- Memo:
- RequestData:

```json
{
    "Owner": {
            "S_PARTYNO": "货主编号",
            "N_PARTYNAME": "货主名称"
        }
    "S_ERPNO": "来源单号",
    "N_MEMO": "备注",
    "ItemSet":[{
     "TObject":{
              "S_TOBJECTID": "商品ID",
              "S_TOBJECTNO": "商品编号",
              "N_TOBJECTNAME": "商品名称",
              "N_TOBJECTUNIT": "单位"
     }
          "S_OUTSPACENO": "出货暂存区储位",
          "S_NEWSPACENO": "帶出原揀貨儲位（如果拣货储位已经放置其他商品，则给空值)",
          "S_ATTNO": "库存属性",
          "S_BATCH": "批号",
          "D_PRESDATE": "效期",
          "I_PRODUCTSTATUS": "商品状态",
          "S_BUSINESSUNITNO": "事业单位",
          "L_QTY": "调整量帶出商品對應的实际揀貨量（未检验确认前） /檢驗量  (检验确认后)"
    }]
}
```