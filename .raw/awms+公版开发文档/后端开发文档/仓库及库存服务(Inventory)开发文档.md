# 仓库及库存服务(Inventory)开发文档

## 版本

| 修订内容 | 版本  | 作者  | 日期  |
| --- | --- | --- | --- |
| 初版(继承自KKmart旧仓) | V1.0 | tong | 2025.1.20 |
| 统一库存更新接口并增加AttNo获取接口 | V1.1 | tong | 2025.1.22 |
| 增加内部调用的储位批量查询接口定义 | V1.2 | tong | 2025.3.31 |
| 增加日结作业数据接口 | V1.3 | tong | 2025.4.3 |
| 增加码头占用接口 | V1.4 | tong | 2025.11.14 |
| 增加加工相关内部接口 | V1.5 | tong | 2025.12.31 |
| 库存更新接口增加重量支持 | V1.6 | tong | 2026.1.26 |
| 添加储位固定检储缓存 | V1.7 | tql |     |
| 增加说明6（#14714） | V1.8 | tong | 2026.4.14 |

## 说明

```
1.公司级服务，管理单个公司多仓的库存帐(异动)记录、日结、商品库存属性、作业参数、资产、储位分区、储位及相关绩效和报表
2.单一职责：只提供业务基础数据支撑
3.不允许产生负库存：服务有错误时有bark提醒和企业微信群组提醒，及时修正逻辑
4.库存数据只存放在mongo，后续看情况增加Redis缓存
5.作业过程中单据保存前库存更新增加try机制
6.不定重非箱均重品 没有库存但是有剩余重量时 保留在库存记录里 //V1.8
```

## 数据结构

```mermaid
flowchart TD
    subgraph 仓库及库存服务数据结构
        库存记录InventoryAccount
        库存量异动记录InventoryAccountLog
        日结主档DailyBalance
        库存属性主档InventoryAttribute
        储位分区主档SpaceCategory
        储位主档Space
        码头主档Dock
        PDA设备PDADevice
        作业参数ParameterDefine
        标签编号设定档ContainerLabelSetting
        容器编号设定档ContainerSetting
        容器主档Container
    end

    库存记录InventoryAccount -->|1:m| 库存量异动记录InventoryAccountLog
    储位分区主档SpaceCategory -->|1:m| 储位主档Space
    储位主档Space -->|1:m| 库存记录InventoryAccount
    库存属性主档InventoryAttribute -->|1:m| 库存记录InventoryAccount
```

## 内部服务接口

### 储位批量查询

- 说明:`作业过程中的储位查询`
- Topic：`InventoryAccountService_SpaceQuery`
- TokenType:`0219`
- Memo: `批量查询,内部服务调用`
- RequestData:

```json
[
 {
   "S_ID":"储位ID",
   "S_SPACENO":"储位編號(内部编号)",
   "N_ALIASNAME":"储位别名(UI显示编号)",
   "I_SPACETYPE": "儲位類別",
   "I_AREATYPE": "分區屬性 支持多个",
   "S_SPACECATEGORYNO": "分區編號",
   "S_ASSIGNOWNERNO":"专属货主编号",
   "S_OWNERNO": "商品指派的货主",
   "S_PRODUCTNO": "指派的商品編號=>需搭配S_OWNERNO条件",
   "S_PRODUCTID": "指派的商品ID=>可单独使用",
   "I_KEEPCONTAINERTYPE": "儲存單位"  
   "I_INBOUNDLOCK": "進貨鎖定"  
   "I_OUTBOUNDLOCK": "出貨鎖定"            
   "I_STATUS": "狀態",
   "I_TEMP": "温层",
   "I_HIGHVALUE":"高单价",
   "I_SPECIALSHAPED":"异形品",
   "I_AUTOMATIONTYPE":"自动化类型",
   "I_ABC": "ABC分类",
   "SpaceIdList":"储位ID清单(,隔开)",
   "SpaceNoList":"内部储位编号清单(,隔开)",
   "SpaceShowNoList":"UI显示的储位编号清单(,隔开)",
   "SpaceCategoryNoList":"储位分区编号清单(,隔开)",
   "S_CELLLINESTART":"储排起",
   "S_CELLLINEEND":"储排讫"，
    "I_AUTOMATIONTYPE": "自动化类型"
 }
]
```

- ResponseData:
  
  ```json
  [
  {
       "S_ID": "儲位S_ID",
      "S_SPACENO": "儲位編號(後台格式)",
      "N_ALIASNAME": "儲位編號(客製化格式)",
      "CommonSet": {
          "I_WIDTHX": "儲位寬度(cm)",
          "I_HEIGHTZ": "儲位高度(cm)",
          "I_LENGTHY": "儲位長度(cm)",
          "F_BULK": "儲位體積(cm^3)",
          "I_CARRYINGWEIGHT": "儲位承重(kg)",
          "I_INBOUNDLOCK": "進貨鎖定 到期自动解锁及未来日期范围则自动置0",
          "I_OUTBOUNDLOCK": "出貨鎖定 到期自动解锁及未来日期范围则自动置0",
          "I_MANAGEAVAILABLE": "有效容積",
          "I_STATUS": "使用狀態",
          "N_STOPREASON": "停用原因",
          "L_MANAGESTACKNUM": "存放板數",
          "I_ABC": "ABC分類",
          "I_KEEPCONTAINERTYPE": "儲存單位/板/箱/件",
          "S_ASSIGNOWNERNO": "專屬貨主",
          "I_SPACETYPE": "儲位類別",
          "I_ASSIGNPRODUCT": "專屬商品",
          "S_SPACECATENO": "分區編號",
          "S_SPACECATENAME": "分區名稱",
          "I_AREATYPE": "分區屬性",
          "I_TEMP": "温层",
          "I_HIGHVALUE": "高单价",
          "I_SPECIALSHAPED": "异形品",
          "I_AUTOMATIONTYPE": "自动化类型"
      },
      "ProductSet":{
          "S_OWNERNO": "貨主編號",
          "S_PRODUCTNO": "商品編號",
          "N_PRODUCTNAME": "商品名稱",
          "L_MANAGEMAX": "最大存量",
          "L_MANAGEMIN": "最低存量",
          "L_MAXBOXQTY": "最大箱量",
          "L_MINBOXQTY": "最低箱量",
          "I_WIDTHX": "寬度(cm)",
          "I_HEIGHTZ": "高度(cm)",
          "I_LENGTHY": "長度(cm)",
          "F_BULK": "體積(cm^3)",
          "L_QTY": "箱入數",
          "F_WEIGHT": "重量",
          "N_TIHIUNI": "堆疊單位",
          "I_PACTI": "每層數量",
          "I_PACHI": "堆疊數量"
      }
  }
  ]
  ```
  

### 批量查询库存账

- 说明:`作业过程中的库存查询`
- Topic: `InventoryAccountService_Query`
- TokenType: `1535`
- RequestData：

```json
[
    {
      "S_OWNERNO": "货主编号",
      "S_PRODUCTNO": "商品编号",
      "S_BATCH": "批号(可空)",
      "D_PRESDATE": "效期(可空)",
      "I_PRODUCTSTATUS": "商品状态",
      "S_ATTNO": "商品库存属性ID",
      "S_SPACENO": "储位编号",
      "S_ID": "库存记录ID",
      "S_CONTAINERNO": "库存容器编号",
      "I_AREATYPE": "储位库存属性ID`int`", //V1.1
      "S_SUPPLIERNO": "`供應商編號`", //V1.9
      "I_AREATYPELIST": "库存属性ID(,隔开)", //V1.6
      "I_MANAGESTORETYPE": "儲位類別`int`", //V1.6
      "S_CELLLINE": "储排", //V1.6
      "S_CELLLINESTART": "储排起", //V1.6
      "S_CELLLINEEND": "储排讫", //V1.6
      "S_SPACECATEGORYNO": "分区编号", //V1.6
      "S_CATEGORYNO": "商品类别编号", //V1.6
      "LogCondition": //V1.6 组条件
        {
            "T_LOGDATESTART": "库存异动时间起(盘点异动盘)",//V1.6
            "T_LOGDATEEND": "库存异动时间讫(盘点异动盘)",//V1.6
            "I_FUNCTYPE": "单据类别(盘点异动盘)`int`"//V1.6
        },
      "ProductNoList": "商品编号清单(,隔开)(盘点差异盘)",//V1.6
      "SpaceNoList": "储位编号清单(,隔开)(盘点差异盘)",//V1.6
      "I_AUTOMATIONTYPE": "自动化类型"
    }
]
```

- ResponseData:

```json
[
    {
        "S_ID": "库存记录ID",
        "S_SPACENO": "储位编号",
        "I_MANAGESTORETYPE": "储位类别`int`",
        "I_AREATYPE": "库存属性`int`",
        "S_SPACECATEGORYNO": "储位分区NO",
        "N_SPACECATEGORYNAME": "储位分区编号",
        "S_ATTNO": "库存属性ID",
        "S_OWNERNO": "货主",
        "S_PRODUCTNO": "商品编号",
        "N_PRODUCTNAME": "商品名称",
        "N_PRODUNIT": "商品单位",
        "S_BATCH": "批号",
        "D_PRESDATE": "效期",
        "I_PRODUCTSTATUS": "商品状态`int`",
        "L_STORAGEQTY": "库存量`int`",
        "L_DISTRIBUTEQTY": "分配量`int`",
        "L_SUPPLYQTY": "在途量`int`",
        "I_CONTAINERTYPE": "容器类型`int`：10=>物流箱 40=>栈板",
        "S_CONTAINERNO": "容器编号",
        "L_OUTBOUNDSUPPLYQTY": "截单补货单占用的补货量可用于出货`int`", //V1.1 
        "S_INNERSPACENO": "内部储位编号格式:P:A:05:0:A", //V1.1
        "L_AVAILABLEQTY": "可用量", //V1.3 
        "N_AVAILABLEQTYUNIT": "可用量单位换算", //V1.3 
        "S_SUPPLIERNO": "`供應商編號`", //V1.9
        "F_WEIGHT": "`库存重量g`"
    }
]
```

### 批量获取或新增库存属性记录

- 说明:`根据商品、批号、效期等物流属性获取唯一商品属性ID`
- Topic: `InventoryAccountService_Sku`
- TokenType: `0115`
- RequestData：

```json
[
    {
      "S_ID": "唯一标识(多笔时用于定位属性ID)*",
      "S_DCNO": "仓库編號*",
      "S_OWNERNO": "货主编号*",
      "S_BUSINESSUNITNO": "事业单位编号",
      "S_SUPPLIERNO": "供应商编号",
      "S_PRODCUTNO": "商品編號*",
      "I_PRODUCTSTATUS": "商品状态*",
      "S_BATCH": "批号",
      "D_PRESDATE": "效期",
      "D_INBOUNDDATE": "入库日期",
      "S_CONTAINERNO": "容器编号",
      "CustomFields": //预留扩展属性
          {
              "{{扩展字段名}}": "扩展字段值"
          }
    }
]
```

- ResponseData:

```json
[
    {
      "S_ID": "传入的唯一标识",
      "S_ATTNO": "商品库存属性ID"
    }
]
```

### 更新库存账

- 说明:`作业过程中的库存账统一更新入口`
- Topic: `InventoryAccountService_Update`
- Token:`1539`
- RequestData：

```json
{
    "TryUpdateFlag": "是否更新尝试:true=>不保存 false=>保存",
    "WaitUpdateDataList": [
      {
        "AllowCreateFlag": "不存在库存时是否允许新增库存:true=>允许",
        "S_SPACENO": "储位编号",
        "S_ATTNO": "库存属性ID",
        "L_STOCHANGEQTY": "库存异动量",
        "L_DISCHANGEQTY": "分配异动量",
        "L_SUPCHANGEQTY": "在途异动量",
        "L_WEIGHTCHANGEG": "不定重品库存异动重量(g),非定重或重量无异动时给0",
         "S_CONTAINERNO": "容器编号（根据业务需要填写），默认给空",
        "I_CONTAINERTYPE": "容器类型 （10=>物流箱 20=>笼车 30=>栈板）",
        "BillObject": {
          "I_FUNCTYPE": "库存异动类型代码，参考下面的清单",
          "I_BILLTYPE": "单据类型代码，传入的单据和来源单参考下面的各作业",
          "S_BILLID": "单据ID 库存占用和在途 的扣减依据",
          "S_BILLNO": "单据编号",
          "S_ERPNO": "来源单号",
          "N_MEMO": "备注(可记录单据明细ID)",
          "PartyRoleSet": { //特殊作业有要求时传入，显示于库存异动日志
            "{{PartyType}}"：{
                    "S_PARTYID":"partyID",
                    "S_PARTYNO":"party编号",
                    "N_PARTYNAME":"party全称",
                    "N_NAME":"party简称"
                }
          }
        }
      }
    ]
  }
```

#### 库存异动类型清单

```json
[
    { "Code": 30102, "Name": "InboundExamine" },
    { "Code": 30103, "Name": "InboundUpload" },
    { "Code": 40104, "Name": "OutboundPick" },
    { "Code": 40105, "Name": "OutboundSumPick" },
    { "Code": 40131, "Name": "OutboundSupplementOut" },
    { "Code": 40132, "Name": "OutboundSupplementIn" },
    { "Code": 40106, "Name": "OutboundBillByCustomer" },
    { "Code": 40107, "Name": "OutboundBillByTruck" },
    { "Code": 50103, "Name": "ReturnExamine" },
    { "Code": 50104, "Name": "ReturnUpload" },
    { "Code": 55105, "Name": "ReturnToSupplier" },
    { "Code": 61111, "Name": "LocationAdjustmentOut" },
    { "Code": 61112, "Name": "LocationAdjustmentIn" },
    { "Code": 62102, "Name": "AttributeAdjustment" },
    { "Code": 62111, "Name": "AttributeAdjustmentOut" },
    { "Code": 62112, "Name": "AttributeAdjustmentIn" },
    { "Code": 63103, "Name": "Scrap" },
    { "Code": 64104, "Name": "OtherInbound" },
    { "Code": 65105, "Name": "OtherOutbound" },
    { "Code": 66111, "Name": "NormalSupplementOut" },
    { "Code": 66112, "Name": "NormalSupplementIn" },
    { "Code": 67102, "Name": "DeliverException" },
    { "Code": 67113, "Name": "DeliverAdjustmentIn" },
    { "Code": 67114, "Name": "DeliverAdjustmentOut" },
    { "Code": 67104, "Name": "ReturnErrorAdjustment" },
    { "Code": 67109, "Name": "ErrorAdjustment" },
    { "Code": 67111, "Name": "ErrorAdjustmentIn" },
    { "Code": 67112, "Name": "ErrorAdjustmentOut" },
    { "Code": 70102, "Name": "ProcessPick" },
    { "Code": 70203, "Name": "ProcessExamine" },
    { "Code": 70204, "Name": "ProcessUpload" },
    { "Code": 90101, "Name": "StockTake" },
    { "Code": 90111, "Name": "StockTakeOut" },
    { "Code": 90112, "Name": "StockTakeIn" }
  ]
```

### 日结作业数据

- 说明:`作业过程中的作业数据，用于日结`
- Topic:`InventoryAccountService_DailyBalanceReceive`
- TokenType: `0700`
- RequestData：

```json
{
  "B_ISADDTYPE": "true=>入 false=>出",
  "S_OWNERNO": "货主编号",
  "N_OWNERNAME": "货主名称",
  "S_CONTRACTTYPE": "单据类型",
  "S_CONTRACTNO": "单据编号",
  "S_PRODUCTNO": "商品编号",
  "N_PRODUCTNAME": "商品名称",
  "S_BATCH": "批号",
  "D_PRESDATE": "效期",
  "S_BUSINESSUNITNO": "事业单位编号",
  "S_PRODUCTSTATUS": "商品状态",
  "L_QTY": "数量(正数)"
}
```

### 储位指派积木参数变更

- 说明:`管理平台修改了储位指派积木参数值后，通知库存服务更新规则`
- Topic:`InventoryAccountService_AssignSpace`
- TokenType: `1501`
- RequestData：

```json
{
   "S_PARAMETERNO":"参数编号"
}
```

### 进货储位指派

- 说明:`进货、杂收储位指派`
- Topic:`InventoryAccountService_AssignSpace`
- TokenType: `1503`
- RequestData：

```json
[{
  "S_ITEMID": "明细ID 传入的唯一标识",
  "S_OWNERNO": "货主编号",
  "S_PRODUCTNO": "商品编号",
  "S_ATTNO": "库存属性ID",
  "L_QTY": "数量",
  "D_PRESDATE":"效期"
}]
```

- ResponseData:

```json
[
    {
      "S_ID": "传入的唯一标识",
      "S_SPACENO": "指派的储位"
    }
]
```

### 进货储位指派校验

- 说明:`进货、杂收储位指派`
- Topic:`InventoryAccountService_AssignSpace`
- TokenType: `1108`
- RequestData：

```json
[{
  "S_ITEMID": "明细ID 传入的唯一标识",
  "S_OWNERNO": "货主编号",
  "S_PRODUCTNO": "商品编号",
  "S_ATTNO": "库存属性ID",
  "L_QTY": "数量",
  "S_SPACENOOLD":"旧储位 UI显示储位编号"
  "S_SPACENO":"UI显示储位编号"
  "NO":"行数",
  "MSG":"1(取第一笔判断，二次确认和提示消息一起弹出 不传默认不一起弹)"
}]
```

- ResponseData:

```json
[
    {
      "S_ID": "传入的唯一标识",
      "S_SPACENO": "指派的储位",
      "Msg":"提示消息code（取值前固定0202）多个,隔开"
    }
]
```

### 进货上架修改儲位彈窗

- 说明:`进货、杂收储位指派`
- Topic:`InventoryAccountService_AssignSpace`
- TokenType: `1505`
- RequestData：

```json
{
  "S_OWNERNO": "货主编号",
  "S_PRODUCTNO": "商品编号",
  "S_ATTNO": "库存属性ID",
  "L_QTY": "数量",
  "S_SPACENO":"UI显示储位编号"
}
```

- ResponseData:

```json
[
    {
      "S_SPACECATENO": "儲位分區編號",
      "S_SPACECATENAME": "儲位分區名稱",
      "S_SPACENO":"儲位編號",
      "I_TEMP": "溫層",
      "I_SPACETYPE": "儲位類別",
      "I_KEEPCONTAINERTYPE":"存儲單位"  
    }
]
```

### 进货上架修改固定拣货储位

- 说明:`进货、杂收储位指派`
- Topic:InventoryAccountService_Space
- TokenType: `0242`
- RequestData：

```json
[
{
  "S_OWNERNO": "货主编号",
  "S_PRODUCTNO": "商品编号",
  "S_SPACENO":"UI显示储位编号"
}
]
```

- ResponseData:

### 码头变更为使用中

- 说明:`码头到货时更新码头使用状态`
- TargetPNS: `InventoryAccountService`
- Topic：`InventoryAccountService_Dock`TokenType:`0239`
- RequestData:

```json
{
      "S_DOCKNO":"码头编号"
}
```

### 加工批次可出货储位筛选

- 说明:`加工批次明细的指定储位筛选`
- TargetPNS: `InventoryAccountService`
- Topic：`InventoryAccountService_Query`TokenType:`1581`
- RequestData:

```json
{
  "S_OWNERNO": "货主编号",
  "S_PRODUCTNO": "商品编号",
  "S_BATCH": "指定的批号",
  "D_PRESDATE": "指定的效期",
  "S_BUSINESSUNITNO": "指定的事业单位编号",
  "S_PRODUCTSTATUS": "指定的商品状态",
  "S_SPACENO": "指定的储位"
}
```

- ResponseData:

```json
{
  "DetailList": {
    "S_SPACENO": "储位编号",
     "I_AREATYPE": "分区属性 下拉同",
     "S_SPACECATEGORYNO":"分区编号",
     "S_PRODUCTNO":"商品编号",
     "I_PRODUCTSTATUS": "商品状态",
     "D_PRESDATE": "商品效期",
     "S_BATCH": "商品批号",
     "L_AVAILABLEQTY": "可用量"
  }
}
```

### 加工批次截单总量试算

- 说明:`加工截单时的总量试算`
- TargetPNS: `InventoryAccountService`
- Topic：`InventoryAccountService_Query`TokenType:`1582`
- RequestData:

```json
[
  "货主|商品编号|指定的商品状态|指定的批号|指定的效期|指定的事业单位|指定的库存储位|订单量"
]
```

- ResponseData:

```json
{
  "DetailList": 
  [
    "货主|商品编号|指定的商品状态|指定的批号|指定的效期|指定的事业单位|指定的库存储位|订单量|可出库存量"
  ]
}
```

### 加工批次截单出货储位指派

- 说明:`加工截单时的库存详细分配和出货储位指派`
- TargetPNS: `InventoryAccountService`
- Topic：`InventoryAccountService_Query`TokenType:`1583`
- RequestData:

```json
[
  "ItemId|货主|商品编号|指定的商品状态|指定的批号|指定的效期|指定的事业单位|指定的库存储位|订单量"
]
```

- ResponseData:

```json
{
  "DetailList": 
  [
    "ItemId|库存属性ID|库存储位|库存商品状态|库存批号|库存效期|库存事业单位|出货量|分区属性|分区编号|分区名称|自动化类型|拣货顺序"
  ]
}
```

### 固定拣货储位缓存

- 说明:`进货、销退回库 杂收 调整 修改储位更新缓存`
- Topic:`InventoryAccountService_AssignSpace`
- TokenType: `1502`
- RequestData：

```json
[{
  "S_CONO": "公司编号",
  "S_COMPANYNO": "仓库编号",
  "S_OWNERNO": "货主编号",
  "S_PRODUCTNO": "商品编号",
  "S_SPACENOOLD": "旧储位（移除）",
  "S_SPACENO":"新储位（添加）"
  "S_ITEMID":"明细单ID"
}]
```

- 上架时删除缓存 旧储位 且ID不传 则删除整个储位Key

```json
[{
  "S_CONO": "公司编号",
  "S_COMPANYNO": "仓库编号",
  "S_OWNERNO": "货主编号",
  "S_PRODUCTNO": "商品编号",
  "S_SPACENOOLD": "旧储位（移除）"
}]
```

### 退货储位指派

- 说明:`退货储位指派`
- Topic:`InventoryAccountService_AssignSpace`
- TokenType: `1511`
- RequestData：

```json
[{
  "S_ITEMID": "明细ID 传入的唯一标识",
  "S_OWNERNO": "货主编号",
  "S_PRODUCTNO": "商品编号",
  "S_ATTNO": "库存属性ID",
  "L_QTY": "数量",
  "D_PRESDATE":"效期",
  "I_RETURNTYPE":"2/退厂 3/报废"
}]
```

- ResponseData:

```json
[
    {
      "S_ID": "传入的唯一标识",
      "S_SPACENO": "指派的储位"
    }
]
```

### 退货储位指派校验

- 说明:`退货储位指派`
- Topic:`InventoryAccountService_AssignSpace`
- TokenType: `1512`
- RequestData：

```json
[{
  "S_ITEMID": "明细ID 传入的唯一标识",
  "S_OWNERNO": "货主编号",
  "S_PRODUCTNO": "商品编号",
  "S_ATTNO": "库存属性ID",
  "L_QTY": "数量",
  "S_SPACENOOLD":"旧储位 UI显示储位编号"
  "S_SPACENO":"UI显示储位编号"
  "NO":"行数",
  "MSG":"1(取第一笔判断，二次确认和提示消息一起弹出 不传默认不一起弹)",
  "I_RETURNTYPE":"2/退厂 3/报废"
}]
```

- ResponseData:

```json
[
    {
      "S_ID": "传入的唯一标识",
      "S_SPACENO": "指派的储位",
      "Msg":"提示消息code（取值前固定0202）多个,隔开"
    }
]
```

### 退货上架修改儲位彈窗

- 说明:`退货储位指派`
- Topic:`InventoryAccountService_AssignSpace`
- TokenType: `1513`
- RequestData：

```json
{
  "S_OWNERNO": "货主编号",
  "S_PRODUCTNO": "商品编号",
  "S_ATTNO": "库存属性ID",
  "L_QTY": "数量",
  "S_SPACENO":"UI显示储位编号",
  "I_RETURNTYPE":"2/退厂 3/报废"
}
```

- ResponseData:

```json
[
    {
      "S_SPACECATENO": "儲位分區編號",
      "S_SPACECATENAME": "儲位分區名稱",
      "S_SPACENO":"儲位編號",
      "I_TEMP": "溫層",
      "I_SPACETYPE": "儲位類別",
      "I_KEEPCONTAINERTYPE":"存儲單位"  
    }
]
```