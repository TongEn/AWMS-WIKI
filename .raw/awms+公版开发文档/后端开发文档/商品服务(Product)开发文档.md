# 商品服务(Product)开发文档

## 版本

| 修订内容 | 版本  | 作者  | 日期  |
| --- | --- | --- | --- |
| 初版  | V1.0 | tong | 2025.3.7 |
| 内部商品批量查询整理 | V1.1 | tong | 2025.3.21 |

## 说明

```
1.公司级服务，管理单个公司的商品和商品类别资料,搭配公版系统全部按货主级处理
2.单一职责：只提供商品资料基础数据支撑
3.数据主存放在mongo，按商品使用频率增加Redis缓存，并设定缓存数上限参数
4.不能直接呼叫作业服务，如有需要请通过Op或其他方式处理
```

## 数据结构

```mermaid
flowchart TD
    subgraph 商品服务数据结构
        商品类别ProductCategories
        商品Product
    end

    商品类别ProductCategories -->|1:m| 商品Product
```

## 内部服务接口

### 商品批量查询

- 说明:`作业过程中的商品查询`
- Topic：`ProductService_ProductQuery`
- TokenType:`0106`
- Memo: `批量查询，此查询会增加到Redis缓存(限定了最大上限)`
- RequestData:

```json
[
 {
   "S_ID":"商品ID",
   "S_OWNERNO":"货主編號",
   "S_PRODUCTNO":"商品编号",
   "S_BARCODE":"商品条码",
   "S_DATAINPUT":"数据输入，支持商品条码和商品编号",
   "S_CATEGORYNO": "商品类别编号",
   "S_SUPPLIERNO":"供应商编号",
   "ProductIdList":"商品ID清单(,隔开)=>可单独使用",
   "ProductNoList":"商品编号清单(,隔开)=>须搭配货主条件"
 }
]
```

- ResponseData:

```json
{
    "S_ID": "S_ID",
    "S_PRODUCTNO": "商品编号",
    "N_PRODUCTNAME": "商品名称",
    "S_CATEGORYNO": "商品类别编号",
    "I_STATUS": "使用状态",
    "CommonSet": {
        "N_CATEGORYNAME": "商品类别名称",
        "N_FORMAT": "商品规格",
        "N_SOURCEPLACE": "产地",
        "I_ABC": "ABC分类",
        "L_SAFEQTY": "安全存量"
    },
    "PartyRoleSet": {
        "Owner": {
            "S_PARTYNO": "货主编号",
            "N_PARTYNAME": "货主名称"
        },
        "Supplier": {
            "S_PARTYNO": "供应商编号",
            "N_PARTYNAME": "供应商名称"
        }
    },
    "InventoryControlSet": {
        "I_BATCHCTRL": "批号控管",
        "I_PRESDATECTRL": "效期控管",
        "I_WEIGHTCTRL": "重量控管",
        "I_SERIALNOCTRL": "序列号控管",
        "I_FIFO":"先进先出"
    },
    "KeepLocationSet": {
        "I_TEMP": "温层",
        "I_SPECIALSHAPED": "是否异形品",
        "I_HIGHVALUE": "是否高单价",
        "I_ASRS": "进立库",
        "I_MINILOAD": "进料箱",
        "I_AGV": "进AGV区"
    },
    "InboundSet": {
        "I_PERIOD": "保存天数",
        "I_RECIPERIOD": "允收天数",
        "I_WEIGHTTYPE": "重量控管类型",
        "I_MERAGEPALLET": "是否可并板",
        "I_PASTELABEL": "是否贴标",
        "I_AUTOASSIGN": "自动指派"
    },
    "OutboundSet": {
        "I_ORDERPERIOD": "允出天数",
        "L_ORDERBATCHQTY": "出货批量",
        "I_ORIBOX": "是否原箱",
        "I_PICKPROIORTY": "拣储优先",
        "I_FRAGILE": "危险标识"
    },
    "ReturnSet": {
        "I_RETURNPERIOD": "允退天数",
        "I_CANRETURN": "是否可退",
        "I_CANRETURNSUPPLIER": "是否可退供应商"
    },
    "AGVSet": {
        "I_AGVTYPE": "AGV类型",
        "I_DEFAULTBOXQTY": "预设箱数",
        "I_BOXINGTYPE": "装箱类型",
        "I_BOXMAXQTY": "装箱最大量",
        "I_BOXMINQTY": "装箱最小量"
    },
    "BarcodeList": [
        {
            "I_DEFAULT": "预设",
            "S_BARCODE": "条码",
            "I_STATUS": "使用状态",
            "I_CANINBOUND": "可进货",
            "I_CANOUTBOUND": "可出货",
            "I_CANRETURN": "可退货"
        }
    ],
    "PackageList": [
     {
        "I_BOXFLAG": "箱单位标记(最大包装)",
        "I_MIDDLEFLAG": "中包装标记",
        "S_BARCODE": "条码",
        "N_PRODUNIT": "包装单位",
        "L_QTY": "包装入数",
        "F_LENGTH": "长度",
        "F_WIDTH": "宽度",
        "F_HEIGHT": "高度",
        "F_BULK": "体积",
        "F_WEIGHT": "重量"
        }
    ],
    "KeepPalletSet": {
        "N_TIHIUNI": "栈板单位",
        "I_PACTI": "每層數量",
        "I_PACHI": "堆疊層數",
        "L_PLTQTY": "满板量"
    } 
}
```

### 商品修改入库日

- 说明:`作业过程中的商品查询`
- Topic：`ProductService_Product`
- TokenType:0126
- Memo: `批量查询，此查询会增加到Redis缓存(限定了最大上限)`
- RequestData:

```json
[
 {
   "S_OWNERNO":"货主編號",
   "ProductNoList":"商品编号清单(,隔开)=>须搭配货主条件",
   "D_LASTINPREDATE":[
     {"商品编号","效期"}
   ]
 }
]
```