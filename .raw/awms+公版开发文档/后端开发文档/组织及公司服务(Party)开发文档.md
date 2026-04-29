# 组织及公司服务(Party)开发文档

## 版本

| 修订内容 | 版本  | 作者  | 日期  |
| --- | --- | --- | --- |
| 初版  | V1.0 | tong | 2025.2.7 |
| 增加内部服务调用接口 | V1.1 | tong | 2025.3.22 |
| 增加运输公司调用接口 | V1.2 | tong | 2026.1.23 |

## 说明

```
1.公司级服务，管理单个公司的多个仓库（公司）、货主(仓库级)、客户(货主)、供应商(货主)、运输公司(货主)
2.单一职责：只提供Party参与方基础数据支撑
3.数据主存放在mongo，其中仓库及货主事业单位同时增加Redis缓存,供应商和客户增加热点缓存
4.不直接呼叫作业服务，如有需要请通过Op或其他方式处理
```

## 数据结构

```mermaid
flowchart TD
    subgraph Party参与方服务数据结构
        Company[公司Company]
        WareHouse[仓库WareHouse]
        Owner[货主事业单位Owner]
      Customer[客户Customer]
        Supplier[供应商Supplier]
        Shipper[货运公司Shipper]
        Route[配送路线主档Route]
        District[行政区划District]
    end

    Company -->|1:m| WareHouse
    WareHouse -->|1:m| Owner
    Owner-->|1:m| Customer
    Owner-->|1:m| Supplier
    Owner-->|1:m| Shipper
    Customer-->|1:m| District
    Route -->|1:m| Customer
```

## 内部服务接口

### 客户批量查询

- 说明:`作业过程中的客户查询`
- Topic：`PartyService_CustomerQuery`
- TokenType:`0027`
- Memo: `批量查询，此查询会增加到Redis缓存(限定了最大上限)`
- RequestData:

```json
[
 {
   "S_ID":"客户ID=>可单独使用",
   "S_OWNERNO":"货主編號",
   "S_CUSTOMERNO":"客户编号=>须搭配货主条件",
   "CustomerIdList":"客户ID清单(,隔开)=>可单独使用",
   "CustomerNoList":"客户编号清单(,隔开)=>须搭配货主条件"
 }
]
```

- ResponseData:

```json
{
    "S_ID": "客户ID"
    "S_PARTYNO": "客户编号",
    "N_PARTYNAME": "客户名称",
    "N_PARTYSHORTNAME": "客户简称",
    "I_STATUS": "客户状态",
    "AddressSet": [{
        "I_DEFAULT": "是否预设",
        "S_ADDRESSNO": "地址編號",
        "S_ZIPCODE": "郵遞區號",
        "N_ADDRESS": "地址",
        "N_ADDRESS1": "地址1",
        "N_ADDRESS2": "地址2",
        "N_ADDRESS3": "地址3",
        "S_FAX": "传真",
        "LinkPerson": {
            "I_DEFAULT": "是否预设",
            "S_PERSONNAME": "聯絡人",
            "S_PHONE": "聯絡人電話",
            "S_EMAIL": "",
            "N_MEMO": ""
        },
        "N_MEMO": ""
    }],
    "CommonSet": {
        "S_ROUTENO": "路線編號",
        "N_ROUTENAME": "路線名稱",
        "N_MEMO": "備註",
        "I_DELIVERYPRIORITY": "路順",
        "I_CUSTOMERTYPE": "客户类型",
        "I_OUTBOUNDCONTAINERTYPE": "出货方式",
        "N_STRENGTHENQUALITY": "加强品质",
        "N_DISTRIBUTION": "配货优先序",
        "N_ACCEPTANCERATIO": "允收比例"
    },
    "PartyRoleSet": {
        "Owner": {
            "S_PARTYID": "货主ID",
            "S_PARTYNO": "货主编号",
            "N_PARTYNAME": "货主名称",
            "N_NAME": ""
        }
    }
}
```

### 供应商批量查询

- 说明:`作业过程中的供应商查询`
- Topic：`PartyService_SupplierQuery`
- TokenType:`0026`
- Memo: `批量查询，此查询会增加到Redis缓存(限定了最大上限)`
- RequestData:

```json
[
 {
   "S_ID":"供应商ID=>可单独使用",
   "S_OWNERNO":"货主編號",
   "S_SUPPLIERNO":"供应商编号=>须搭配货主条件",
   "SupplierIdList":"供应商ID清单(,隔开)=>可单独使用",
   "SupplierNoList":"供应商编号清单(,隔开)=>须搭配货主条件"
 }
]
```

- ResponseData:

```json
{
      "S_ID":"供应商ID".
      "S_SUPPLIERNO": "供应商編號",
      "N_SUPPLIERNAME": "供应商名稱",
      "N_SUPPLIERSHORTNAME": "供应商简称",
      "I_STATUS": "使用状态",    
      "PartyRoleSet": {  
         "Owner": {
            "S_PARTYNO": "货主编号",
            "N_NAME": "货主名称"
          }
      },      
      "CommonSet": {              
                 "N_MEMO":"备注",
                 "S_LINKPERSON": "联络人名称",  
                 "S_LINKPERSONTEL": "联络人电话",  
                 "S_POST": "邮递区号",  
                 "I_RETURNTYPE": " 退货方式",  
                 "S_FAX": "传真",  
                 "S_ADVANCETIMES": "预进时间起",  
                 "S_ADVANCETIMEE": "预进时间止",  
                 "S_ADDRESS": "详细地址",  
                 "I_EARNMORE": "是否可溢收"
                }, 
       "AddressSet"：[
                  {
                    "S_ADDRESSNO": "编号", 
                     "S_ZIPCODE": "邮政编码",
                     "N_ADDRESS": "地址", 
                     "S_FAX": "传真",    
                     "I_PURPOSE": "用途",      
                 }]                 
  }
```

### 运输公司批量查询

- 说明:`作业过程中的运输公司查询 内部服务调用`
- Topic：`PartyService_Query`
- TokenType:`0094`
- Memo: `批量查询，此查询会增加到Redis缓存(限定了最大上限)`
- RequestData:

```json
[
 {
   "S_ID":"运输公司ID=>可单独使用",
   "S_OWNERNO":"货主編號",
   "S_SHIPPERNO":"运输公司编号=>须搭配货主条件",
   "ShipperIdList":"运输公司ID清单(,隔开)=>可单独使用",
   "ShipperNoList":"运输公司编号清单(,隔开)=>须搭配货主条件"
 }
]
```

- ResponseData:

```json
{
    "S_ID": "ID"
    "S_SHIPPERNO": "运输公司编号",
    "N_SHIPPERNAME": "运输公司名称",
    "I_STATUS": "启用状态 下拉=>I_USING",
    "PartyRoleSet": {
        "Owner": {
            "S_PARTYNO": "货主编号",
            "N_PARTYNAME": "货主名称",
            "N_NAME": "货主简称"
        }
    },
   "CommonSet": {
        "S_CONTACTNO": "契客代码",
        "S_SUBPARTYNO": "子厂商编号",
        "N_MEMO": "备注"，
        "I_REPEATFLAG": "取后是否重复"， 
      "I_ADDRRIVALNOFLAG": "截单取到著站"， 
        "L_PACKAGELENGTH": "包裹编号长度"
    },
    "LinkPersonSet": [
    {
            "I_DEFAULT": "是否预设 下拉=>I_YN",
            "S_PERSONNAME": "聯絡人",
            "S_PHONE": "聯絡人電話",
            "N_MEMO": "备注"
        }]
}
```