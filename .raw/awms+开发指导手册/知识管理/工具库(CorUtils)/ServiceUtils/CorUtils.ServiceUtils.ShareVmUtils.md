# CorUtils.ServiceUtils.ShareVmUtils

﻿

Toggle navigation

![](../logo.svg)

- 

[Show / Hide Table of Contents](#sidetoggle)

# Class ShareVmUtils

##### Inheritance

System.Object

ShareVmUtils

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
public class ShareVmUtils
```

### Fields

#### ResponseKeyExpireMinutes

回复Key的过期分钟数

##### Declaration

```
public static double ResponseKeyExpireMinutes
```

##### Field Value

| Type | Description |
| --- | --- |
| System.Double |     |

### Methods

#### AddToFormPool(List&lt;String&gt;)

加到Service FormPool

##### Declaration

```
public static void AddToFormPool(List<string> toAddFormRedisKeyList)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| List&lt;System.String&gt; | toAddFormRedisKeyList | KeyList |

#### AddToFormPool(String)

加到Service FormPool

##### Declaration

```
public static void AddToFormPool(string toAddFormRedisKey)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | toAddFormRedisKey | 单个Key |

#### CheckServiceHealth(String)

校验某个服务是否有存活的实例

##### Declaration

```
public static bool CheckServiceHealth(string serviceName)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | serviceName | 服务名 |

##### Returns

| Type | Description |
| --- | --- |
| System.Boolean |     |

#### CorShareCheck(Object, Object)

Service收到作业请求时的共用校验

##### Declaration

```
public static bool CorShareCheck(dynamic paramJsonObj, dynamic execResult)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Object | paramJsonObj | paramJsonObj |
| System.Object | execResult | Visitor execResult |

##### Returns

| Type | Description |
| --- | --- |
| System.Boolean | true/false |

#### GenerateResponseKeyData(String, Object, List&lt;Object&gt;)

返回UI的数据封装为RedisKey

##### Declaration

```
public static List<string> GenerateResponseKeyData(string responseType, dynamic headJson, List<dynamic> itemJsonList)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | responseType | 作业类型 |
| System.Object | headJson | 单头数据 |
| List&lt;System.Object&gt; | itemJsonList | 明细数据 |

##### Returns

| Type | Description |
| --- | --- |
| List&lt;System.String&gt; |     |

#### GenResponseKey(String, String, String)

生成一个固定格式的ResponseKey

##### Declaration

```
public static string GenResponseKey(string type, string indtNo, string companyNo)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | type | 类型  |
| System.String | indtNo | 业态  |
| System.String | companyNo | 仓库编号 |

##### Returns

| Type | Description |
| --- | --- |
| System.String | ResponseKey |

#### GetDiscoveryService()

服务发现

##### Declaration

```
public static DiscoveryService GetDiscoveryService()
```

##### Returns

| Type | Description |
| --- | --- |
| AgileConfig.Client.RegisterCenter.DiscoveryService |     |

#### GetEmpPartyRoleSet(Object)

从Request获取人员PartySet

##### Declaration

```
public static dynamic GetEmpPartyRoleSet(dynamic requestJsonObj)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Object | requestJsonObj |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Object |     |

#### GetHeartBeatMessage()

获取心跳包消息

##### Declaration

```
public static string GetHeartBeatMessage()
```

##### Returns

| Type | Description |
| --- | --- |
| System.String |     |

#### GetNowTimeString()

返回固定格式的当前时间字符串

##### Declaration

```
public static string GetNowTimeString()
```

##### Returns

| Type | Description |
| --- | --- |
| System.String | 格式范例:2022/3/30 15:46:12 |

#### InitConditionGroup()

##### Declaration

```
public static Dictionary<string, Dictionary<string, string>> InitConditionGroup()
```

##### Returns

| Type | Description |
| --- | --- |
| Dictionary&lt;System.String, Dictionary<System.String, System.String&gt;> |     |

#### IsPropertyExist(Object, String)

判断dynamic类型的数据对象是否存在某个属性

##### Declaration

```
public static bool IsPropertyExist(dynamic data, string propertyname)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Object | data | dynamic对象 |
| System.String | propertyname | 属性名 |

##### Returns

| Type | Description |
| --- | --- |
| System.Boolean | true/false |

#### JudgePreVisitorResult(Object, Object)

判断前一个Visitor是否执行失败

##### Declaration

```
public static bool JudgePreVisitorResult(dynamic preVisitorResult, dynamic rv)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Object | preVisitorResult | 前一个Visitor的execResult |
| System.Object | rv  | 当前Visitor的Result |

##### Returns

| Type | Description |
| --- | --- |
| System.Boolean | 前一个Visitor执行结果:true:正常 false:失败 |

#### NotifyByBarkAsync(String, String)

推送消息到Bark

##### Declaration

```
public static void NotifyByBarkAsync(string title, string log)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | title | 消息标题 |
| System.String | log | 消息内容 |

#### ParseKafkaMessage(Object)

解析KafkaMessage成三个JsonObj:Kafka\\Request\\Head\\ItemArray

##### Declaration

```
public static dynamic ParseKafkaMessage(dynamic paramJsonObj)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Object | paramJsonObj | KafkaMessage |

##### Returns

| Type | Description |
| --- | --- |
| System.Object |     |

#### ParseKafkaMessageFromService(Object, Object)

解析出Service返回的RedisKey数组第一笔

##### Declaration

```
public static string ParseKafkaMessageFromService(dynamic resultObject, dynamic execResult)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Object | resultObject | KafkaApi返回的对象 |
| System.Object | execResult | Visitor执行结果对象 |

##### Returns

| Type | Description |
| --- | --- |
| System.String | RedisKey数组第一笔 |

#### RegisterService(String, String, List&lt;String&gt;, String)

服务注册

##### Declaration

```
public static void RegisterService(string serviceId, string serviceName, List<string> metaData, string alarmUrl = "")
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | serviceId | 唯一服务ID |
| System.String | serviceName | 服务名 |
| List&lt;System.String&gt; | metaData | 服务的相关信息 |
| System.String | alarmUrl | 告警地址 |

#### RemoveFromFormPool(String)

从Service Pool和memoryDB移除【注意只从MemoryDB移除了单头】

##### Declaration

```
public static void RemoveFromFormPool(string toRemoveFormRedisKey)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | toRemoveFormRedisKey |     |

#### RemoveFromFormPool(String, List&lt;String&gt;, Int32)

从Service Pool和memoryDB移除单据，并设定Redis过期天数

##### Declaration

```
public static void RemoveFromFormPool(string toRemoveFormRedisKey, List<string> toRemoveFormItemRedisKeyList, int expireDays)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | toRemoveFormRedisKey |     |
| List&lt;System.String&gt; | toRemoveFormItemRedisKeyList |     |
| System.Int32 | expireDays |     |

#### SetFailExecResult(Object, String)

设定错误代码和错误讯息到execResult

##### Declaration

```
public static void SetFailExecResult(dynamic execResult, string failMsg)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Object | execResult | 要设定的execResult |
| System.String | failMsg | 错误讯息 |

#### SetQueryResponseData(String, String, String, List&lt;Object&gt;)

返回多条数据查询的ResponseredisKey

##### Declaration

```
public static string SetQueryResponseData(string type, string indtNo, string companyNo, List<dynamic> redisDatas)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | type | 类型  |
| System.String | indtNo | 业态  |
| System.String | companyNo | 仓库编号 |
| List&lt;System.Object&gt; | redisDatas |     |

##### Returns

| Type | Description |
| --- | --- |
| System.String | ResponseKey |

#### SetQueryResponseData(String, String, String, Object)

返回单条数据查询的ResponseredisKey

##### Declaration

```
public static string SetQueryResponseData(string type, string indtNo, string companyNo, dynamic redisData)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | type | 类型  |
| System.String | indtNo | 业态  |
| System.String | companyNo | 仓库编号 |
| System.Object | redisData | 需要返回的RedisData |

##### Returns

| Type | Description |
| --- | --- |
| System.String | ResponseKey |

#### SetQueryResponseDataBatchSet(String, String, String, List&lt;Object&gt;)

返回多条数据查询的ResponseredisKey

##### Declaration

```
public static string SetQueryResponseDataBatchSet(string type, string indtNo, string companyNo, List<dynamic> redisDatas)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | type | 类型  |
| System.String | indtNo | 业态  |
| System.String | companyNo | 仓库编号 |
| List&lt;System.Object&gt; | redisDatas |     |

##### Returns

| Type | Description |
| --- | --- |
| System.String | ResponseKey |

#### SetResponseData(String, String, String, List&lt;String&gt;)

返回带数据的ResponseKey

##### Declaration

```
public static string SetResponseData(string type, string indtNo, string companyNo, List<string> redisKeys)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | type | 类型  |
| System.String | indtNo | 业态  |
| System.String | companyNo | 仓库编号 |
| List&lt;System.String&gt; | redisKeys |     |

##### Returns

| Type | Description |
| --- | --- |
| System.String | ResponseKey |

#### SetResponseData(String, String, String, Object)

返回带数据的ResponseKey

##### Declaration

```
public static string SetResponseData(string type, string indtNo, string companyNo, dynamic redisData)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | type | 类型  |
| System.String | indtNo | 业态  |
| System.String | companyNo | 仓库编号 |
| System.Object | redisData | 需要返回的RedisData |

##### Returns

| Type | Description |
| --- | --- |
| System.String | ResponseKey |

#### SetResponseData(String, String, String, String)

返回带数据的ResponseKey

##### Declaration

```
public static string SetResponseData(string type, string indtNo, string companyNo, string redisKey)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | type | 类型  |
| System.String | indtNo | 业态  |
| System.String | companyNo | 仓库编号 |
| System.String | redisKey | 需要返回的单个RedisKey或者以,分割的多个Key |

##### Returns

| Type | Description |
| --- | --- |
| System.String | ResponseKey |

#### SetResponseTokenObject(String, String, String, String, String)

设定一个需要返回的TokenObject

##### Declaration

```
public static dynamic SetResponseTokenObject(string dcId, string placeId, string instanceId, string tokenType, string topic)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | dcId |     |
| System.String | placeId |     |
| System.String | instanceId |     |
| System.String | tokenType |     |
| System.String | topic |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Object |     |

#### SetSendTokenObject(String, String, String, String, Object)

设定一个发送的TokenObject

##### Declaration

```
public static dynamic SetSendTokenObject(string dcId, string placeId, string instanceId, string tokenType, dynamic data)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | dcId |     |
| System.String | placeId |     |
| System.String | instanceId |     |
| System.String | tokenType |     |
| System.Object | data |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Object |     |

#### setTopicResultFromRequest(Object)

##### Declaration

```
public static dynamic setTopicResultFromRequest(dynamic kafkaJsonObj)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Object | kafkaJsonObj |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Object |     |

#### SetVmToInitState()

初始化Vm的MemoryDb

##### Declaration

```
public static void SetVmToInitState()
```

#### StrReturnRediskey(String)

##### Declaration

```
public static List<string> StrReturnRediskey(string rediskey)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | rediskey |     |

##### Returns

| Type | Description |
| --- | --- |
| List&lt;System.String&gt; |     |

### Extension Methods

[ObjectExtensions.DeepClone(Object)](CorUtils.ObjectExtensions.html#CorUtils_ObjectExtensions_DeepClone_System_Object_)

[ObjectExtensions.DeepClone&lt;T&gt;(T)](CorUtils.ObjectExtensions.html#CorUtils_ObjectExtensions_DeepClone__1___0_)

[ObjectExtensions.IsNullOrEmpty&lt;T&gt;(T)](CorUtils.ObjectExtensions.html#CorUtils_ObjectExtensions_IsNullOrEmpty__1___0_)

[ObjectExtensions.IfNull&lt;T&gt;(T, T)](CorUtils.ObjectExtensions.html#CorUtils_ObjectExtensions_IfNull__1___0___0_)

[ObjectExtensions.ToJsonString(Object, JsonSerializerSettings)](CorUtils.ObjectExtensions.html#CorUtils_ObjectExtensions_ToJsonString_System_Object_Newtonsoft_Json_JsonSerializerSettings_)

[ObjectExtensions.ReferenceEquals(Object, Object)](CorUtils.ObjectExtensions.html#CorUtils_ObjectExtensions_ReferenceEquals_System_Object_System_Object_)

[ObjectExtensions.IsDefaultValue(Object)](CorUtils.ObjectExtensions.html#CorUtils_ObjectExtensions_IsDefaultValue_System_Object_)

[ObjectExtensions.Next&lt;T1, T2&gt;(T1, Func&lt;T1, T2&gt;)](CorUtils.ObjectExtensions.html#CorUtils_ObjectExtensions_Next__2___0_System_Func___0___1__)

[GenericTypeExtensions.GetGenericTypeName(Object)](CorUtils.CommonUtils.Extensions.GenericTypeExtensions.html#CorUtils_CommonUtils_Extensions_GenericTypeExtensions_GetGenericTypeName_System_Object_)

- 

##### In This Article

[Back to top](#top) Generated by **DocFX**