# CorUtils.ServiceUtils.CommonConstants

﻿

Toggle navigation

![](../logo.svg)

- 

[Show / Hide Table of Contents](#sidetoggle)

# Class CommonConstants

Service使用的一些共用常量

##### Inheritance

System.Object

CommonConstants

##### Inherited Members

System.Object.Equals(System.Object)

System.Object.Equals(System.Object, System.Object)

System.Object.GetHashCode()

System.Object.GetType()

System.Object.MemberwiseClone()

System.Object.ReferenceEquals(System.Object, System.Object)

System.Object.ToString()

###### **Namespace**: [CorUtils.ServiceUtils](CorUtils.ServiceUtils.html)

###### **Assembly**: CorUtils.dll

##### Syntax

```
public static class CommonConstants
```

### Fields

#### ASSIGNEDSPACE

校验储位

##### Declaration

```
public const string ASSIGNEDSPACE = "GetVerifyAssignedSpace"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### CACHEKEY_EXPIRY_MINUTE

CacheKey的默认过期分钟数,其他服务获取的资料

##### Declaration

```
public const double CACHEKEY_EXPIRY_MINUTE = 5
```

##### Field Value

| Type | Description |
| --- | --- |
| System.Double |     |

#### CHECKINVENTORYEXISTS

校验盘点库存是否存在

##### Declaration

```
public const string CHECKINVENTORYEXISTS = "CheckInventoryExists"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### CONFIRMINVENTORY

盘点审核确认改库存账

##### Declaration

```
public const string CONFIRMINVENTORY = "ConfirmInventory"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### DCORDER_REDISKEY_INFIX

DcOrderRedisKey中缀

##### Declaration

```
public const string DCORDER_REDISKEY_INFIX = ":sId:"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### FORM_REDISKEY_INFIX

Form RedisKey中缀

##### Declaration

```
public const string FORM_REDISKEY_INFIX = ":Id:"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### GETATTNO

获取SKUID

##### Declaration

```
public const string GETATTNO = "GetMerchandiseAttribute"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### GETINVENTORYLIST

获取盘点库存明细

##### Declaration

```
public const string GETINVENTORYLIST = "GetInventoryList"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### GETPARTYS

获取Party资料

##### Declaration

```
public const string GETPARTYS = "GetPartys"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### GETPRODUCTS

获取商品资料

##### Declaration

```
public const string GETPRODUCTS = "GetProducts"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### KAFKA_PRODUCTSERVICE_SERVICEID

ProductService的名字 用在Kafka的讯息标识

##### Declaration

```
public const string KAFKA_PRODUCTSERVICE_SERVICEID = "ProductService"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### LIST_TAKE_QTY

当多数据需要提醒时，设定取数据的前几笔，不需要全部提示到UI

##### Declaration

```
public const int LIST_TAKE_QTY = 5
```

##### Field Value

| Type | Description |
| --- | --- |
| System.Int32 |     |

#### NOTIFYPNSMANAGERSTART

启动后通知PNSManager

##### Declaration

```
public const string NOTIFYPNSMANAGERSTART = "NotifyPNSManagerStart"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### ORDER_REDISKEY_INFIX

OrderRedisKey中缀

##### Declaration

```
public const string ORDER_REDISKEY_INFIX = ":sId:"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### PARTY_TOKEN_ADDRESS

PartySERVICE相关 路线编号 资料的Token:N_ADDRESS

##### Declaration

```
public const string PARTY_TOKEN_ADDRESS = "Contacter.N_ADDRESS"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### PARTY_TOKEN_ADDRESSID

PartySERVICE相关 路线编号 资料的Token:S_ADDRESSID

##### Declaration

```
public const string PARTY_TOKEN_ADDRESSID = "Contacter.S_ADDRESSID"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### PARTY_TOKEN_ADDRESSNO

PartySERVICE相关 路线编号 资料的Token:S_ADDRESSNO

##### Declaration

```
public const string PARTY_TOKEN_ADDRESSNO = "Contacter.S_ADDRESSNO"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### PARTY_TOKEN_DELIVERYPRIORITY

PartySERVICE相关 路顺 资料的Token:I_DELIVERYPRIORITY

##### Declaration

```
public const string PARTY_TOKEN_DELIVERYPRIORITY = "ManagementSet.I_DELIVERYPRIORITY"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### PARTY_TOKEN_POSTALCODE

PartySERVICE相关 路线编号 资料的Token:S_POSTALCODE

##### Declaration

```
public const string PARTY_TOKEN_POSTALCODE = "Contacter.S_POSTALCODE"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### PARTY_TOKEN_ROUTENAME

PartySERVICE相关 路线编号 资料的Token:S_ROUTENAME

##### Declaration

```
public const string PARTY_TOKEN_ROUTENAME = "ManagementSet.Route.N_NAME"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### PARTY_TOKEN_ROUTENO

PartySERVICE相关 路线编号 资料的Token:S_ROUTENO

##### Declaration

```
public const string PARTY_TOKEN_ROUTENO = "ManagementSet.Route.S_ROUTENO"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### PNSBATCHINFO_BATCHNO_TOKEN

BATCHSET里BatchNo的token

##### Declaration

```
public const string PNSBATCHINFO_BATCHNO_TOKEN = "S_BATCHNO"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### PNSBATCHINFO_BATCHSET_TOKEN

PNS-BatchN BatchIntoSet的token

##### Declaration

```
public const string PNSBATCHINFO_BATCHSET_TOKEN = "BatchNoSet"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### PNSBATCHINFO_ENDTIME_TOKEN

BATCHSET里代表Batch是否结束的token

##### Declaration

```
public const string PNSBATCHINFO_ENDTIME_TOKEN = "D_ENDTIME"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### PNSBATCHINFO_IBND_PREFIX

PNS-BatchNO 进货批次服务命名

##### Declaration

```
public const string PNSBATCHINFO_IBND_PREFIX = "PurchaseIBndService"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### PNSBATCHINFO_OBND_PREFIX

PNS-BatchNO 出货批次服务命名

##### Declaration

```
public const string PNSBATCHINFO_OBND_PREFIX = "SalesOBndService"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### PNSBATCHINFO_RBND_PREFIX

PNS-BatchNO 退货批次服务命名

##### Declaration

```
public const string PNSBATCHINFO_RBND_PREFIX = "ReturnIBndService"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### PNSBATCHINFO_REDISKEY_PREFIX

PNS-BatchNO redisKey前缀

##### Declaration

```
public const string PNSBATCHINFO_REDISKEY_PREFIX = "PnsBatchInfo:S_ID:"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### PRODUCT_TOKEN_AVGWEIGHTBOX

箱均重

##### Declaration

```
public const string PRODUCT_TOKEN_AVGWEIGHTBOX = "ManagementSpecTypeSet.I_AVGWEIGHTBOX"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### PRODUCT_TOKEN_BATCHCTRL

PRODUCTSERVICE商品相关资料的Token:I_BATCHCTRL

##### Declaration

```
public const string PRODUCT_TOKEN_BATCHCTRL = "ManagementSpecTypeSet.I_BATCHCTRL"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### PRODUCT_TOKEN_BRANCHSTORE

PRODUCTSERVICE商品相关资料的Token:I_BRANCHSTORE

##### Declaration

```
public const string PRODUCT_TOKEN_BRANCHSTORE = "ManagementSpecTypeSet.I_BRANCHSTORE"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### PRODUCT_TOKEN_CATEGORYNO

PRODUCTSERVICE商品相关资料的Token:S_CATEGORYNO

##### Declaration

```
public const string PRODUCT_TOKEN_CATEGORYNO = "ProductCategorySet.S_CATEGORYNO"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### PRODUCT_TOKEN_CONTAINERTYPE

PRODUCTSERVICE商品相关资料的Token:I_CONTAINERTYPE

##### Declaration

```
public const string PRODUCT_TOKEN_CONTAINERTYPE = "ProdContainer.01[0].I_CONTAINERTYPE"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### PRODUCT_TOKEN_FORMAT

PRODUCTSERVICE商品相关资料的Token:N_FORMAT

##### Declaration

```
public const string PRODUCT_TOKEN_FORMAT = "StaticSpecTypeSet.N_FORMAT"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### PRODUCT_TOKEN_ORDERBATCHQTY

PRODUCTSERVICE商品相关资料的Token:L_ORDERBATCHQTY 出货批量

##### Declaration

```
public const string PRODUCT_TOKEN_ORDERBATCHQTY = "InventorySpecTypeSet.L_ORDERBATCHQTY"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### PRODUCT_TOKEN_ORDERPERIOD

PRODUCTSERVICE商品相关资料的Token:I_ORDERPERIOD

##### Declaration

```
public const string PRODUCT_TOKEN_ORDERPERIOD = "ManagementSpecTypeSet.I_ORDERPERIOD"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### PRODUCT_TOKEN_PERIOD

PRODUCTSERVICE商品相关资料的Token:I_PERIOD

##### Declaration

```
public const string PRODUCT_TOKEN_PERIOD = "StaticSpecTypeSet.I_PERIOD"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### PRODUCT_TOKEN_PRESDATECTRL

PRODUCTSERVICE商品相关资料的Token:I_PRESDATECTRL

##### Declaration

```
public const string PRODUCT_TOKEN_PRESDATECTRL = "ManagementSpecTypeSet.I_PRESDATECTRL"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### PRODUCT_TOKEN_PRODUCTID

PRODUCTSERVICE商品相关资料的Token:S_ID

##### Declaration

```
public const string PRODUCT_TOKEN_PRODUCTID = "S_ID"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### PRODUCT_TOKEN_PRODUCTNAME

PRODUCTSERVICE商品相关资料的Token:N_NAME

##### Declaration

```
public const string PRODUCT_TOKEN_PRODUCTNAME = "StaticSpecTypeSet.N_NAME"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### PRODUCT_TOKEN_PRODUCTNO

PRODUCTSERVICE商品相关资料的Token:S_PRODUCTNO

##### Declaration

```
public const string PRODUCT_TOKEN_PRODUCTNO = "S_PRODUCTNO"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### PRODUCT_TOKEN_RECIPERIOD

PRODUCTSERVICE商品相关资料的Token:I_RECIPERIOD

##### Declaration

```
public const string PRODUCT_TOKEN_RECIPERIOD = "ManagementSpecTypeSet.I_RECIPERIOD"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### PRODUCT_TOKEN_STATUS

PRODUCTSERVICE商品相关资料的Token:I_STATUS

##### Declaration

```
public const string PRODUCT_TOKEN_STATUS = "I_STATUS"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### PRODUCT_TOKEN_TEMP

PRODUCTSERVICE商品相关资料的Token:I_TEMP

##### Declaration

```
public const string PRODUCT_TOKEN_TEMP = "StaticSpecTypeSet.I_TEMP"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### PRODUCT_TOKEN_WEIGHCTL

控管重量

##### Declaration

```
public const string PRODUCT_TOKEN_WEIGHCTL = "PackingSpecTypeSet.I_WEIGHT"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### PRODUCT_TOKEN_WEIGHTTYPE

重量控管方式

##### Declaration

```
public const string PRODUCT_TOKEN_WEIGHTTYPE = "PackingSpecTypeSet.I_WEIGHTTYPE"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### PUBLISHER_COMMON_TOKENTYPE

调用PUBLISJER的通用TOKENTYPE

##### Declaration

```
public const string PUBLISHER_COMMON_TOKENTYPE = "10000"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### REQUEST_DEFAULT_ITEMNAME

Request的默认ItemName

##### Declaration

```
public const string REQUEST_DEFAULT_ITEMNAME = "ItemSet"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### RESPONSEKEY_EXPIRY_MINUTE

responseKey的默认过期分钟数，此参数被弃用，已移入PNSConfig

##### Declaration

```
public const double RESPONSEKEY_EXPIRY_MINUTE = 5
```

##### Field Value

| Type | Description |
| --- | --- |
| System.Double |     |

#### SERVICE_INIFILENAME

本地INI文件路径

##### Declaration

```
public const string SERVICE_INIFILENAME = "Configuration/service.ini"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### TABLENAME_DCORDER

DcOrder的TableName

##### Declaration

```
public const string TABLENAME_DCORDER = "Contract"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### TABLENAME_DCORDERITEM

DcOrderItem的TableName

##### Declaration

```
public const string TABLENAME_DCORDERITEM = "ContractItem"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### TABLENAME_FORM

Form的TableName

##### Declaration

```
public const string TABLENAME_FORM = "Contract"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### TABLENAME_FORMITEM

FormItem的TableName

##### Declaration

```
public const string TABLENAME_FORMITEM = "ContractItem"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### TABLENAME_ORDER

ORDER的TableName

##### Declaration

```
public const string TABLENAME_ORDER = "Contract"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### TABLENAME_ORDERITEM

ORDERItem的TableName

##### Declaration

```
public const string TABLENAME_ORDERITEM = "ContractItem"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### TABLENAME_PARTY

Party的表名字

##### Declaration

```
public const string TABLENAME_PARTY = "Party"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### TABLENAME_PRODUCT

Product的表名字

##### Declaration

```
public const string TABLENAME_PRODUCT = "Product"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### VISITOR_DONEEVENTCODE_KEYNAME

Visitor RedisConfig配置的默认返回DoneEventCode的KeyName

##### Declaration

```
public const string VISITOR_DONEEVENTCODE_KEYNAME = "Default"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### VISITOR_FAIL_CODE

失败代码

##### Declaration

```
public const int VISITOR_FAIL_CODE = 0
```

##### Field Value

| Type | Description |
| --- | --- |
| System.Int32 |     |

#### VISITOR_SUCCESS_CODE

成功代码

##### Declaration

```
public const int VISITOR_SUCCESS_CODE = 1
```

##### Field Value

| Type | Description |
| --- | --- |
| System.Int32 |     |

#### VISITOR_SUCCESS_MSG

成功消息

##### Declaration

```
public const string VISITOR_SUCCESS_MSG = "success"
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

- 

##### In This Article

[Back to top](#top) Generated by **DocFX**