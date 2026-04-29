# CorUtils.Models.KafkaMsg

﻿

Toggle navigation

![](../logo.svg)

- 

[Show / Hide Table of Contents](#sidetoggle)

# Class KafkaMsg

Kafaka消息类型

##### Inheritance

System.Object

KafkaMsg

##### Inherited Members

System.Object.Equals(System.Object)

System.Object.Equals(System.Object, System.Object)

System.Object.GetHashCode()

System.Object.GetType()

System.Object.MemberwiseClone()

System.Object.ReferenceEquals(System.Object, System.Object)

System.Object.ToString()

###### **Namespace**: [CorUtils.Models](CorUtils.Models.html)

###### **Assembly**: CorUtils.dll

##### Syntax

```
public class KafkaMsg
```

### Constructors

#### KafkaMsg()

##### Declaration

```
public KafkaMsg()
```

### Properties

#### DcNO

仓库编号

##### Declaration

```
public string DcNO { get; set; }
```

##### Property Value

| Type | Description |
| --- | --- |
| System.String |     |

#### RequestData

请求的具体Data对象

##### Declaration

```
public dynamic RequestData { get; set; }
```

##### Property Value

| Type | Description |
| --- | --- |
| System.Object |     |

#### RequestProcessNo

处理批次编号 默认1

##### Declaration

```
public string RequestProcessNo { get; set; }
```

##### Property Value

| Type | Description |
| --- | --- |
| System.String |     |

#### RequestProcessRecordNo

处理顺序号 默认1

##### Declaration

```
public string RequestProcessRecordNo { get; set; }
```

##### Property Value

| Type | Description |
| --- | --- |
| System.String |     |

#### RequestType

请求类型

##### Declaration

```
public string RequestType { get; set; }
```

##### Property Value

| Type | Description |
| --- | --- |
| System.String |     |

#### ResponseInstanceId

返回的实例ID 默认空

##### Declaration

```
public string ResponseInstanceId { get; set; }
```

##### Property Value

| Type | Description |
| --- | --- |
| System.String |     |

#### ResponsePlaceId

返回的PlaceID 默认空

##### Declaration

```
public string ResponsePlaceId { get; set; }
```

##### Property Value

| Type | Description |
| --- | --- |
| System.String |     |

#### ResponseTokenType

返回的ToeknType 默认空

##### Declaration

```
public string ResponseTokenType { get; set; }
```

##### Property Value

| Type | Description |
| --- | --- |
| System.String |     |

#### SourceInstanceId

发送实例ID 默认0001

##### Declaration

```
public string SourceInstanceId { get; set; }
```

##### Property Value

| Type | Description |
| --- | --- |
| System.String |     |

#### SourcePlaceId

发送Service的PlaceId

##### Declaration

```
public string SourcePlaceId { get; set; }
```

##### Property Value

| Type | Description |
| --- | --- |
| System.String |     |

#### SourceServiceId

发送Service

##### Declaration

```
public string SourceServiceId { get; set; }
```

##### Property Value

| Type | Description |
| --- | --- |
| System.String |     |

#### TargetServiceId

目标Service

##### Declaration

```
public string TargetServiceId { get; set; }
```

##### Property Value

| Type | Description |
| --- | --- |
| System.String |     |

#### TargetTokenType

目标Service的TokenType

##### Declaration

```
public string TargetTokenType { get; set; }
```

##### Property Value

| Type | Description |
| --- | --- |
| System.String |     |

#### TopicName

发送到的Topic名称

##### Declaration

```
public string TopicName { get; set; }
```

##### Property Value

| Type | Description |
| --- | --- |
| System.String |     |

#### TopicNameResult

处理完成后需要返回到的Topic名称

##### Declaration

```
public string TopicNameResult { get; set; }
```

##### Property Value

| Type | Description |
| --- | --- |
| System.String |     |

#### WaitSeconds

等待数据返回超时时间

##### Declaration

```
public int WaitSeconds { get; set; }
```

##### Property Value

| Type | Description |
| --- | --- |
| System.Int32 |     |

#### WebData

WebData 必须包含业态和仓库

##### Declaration

```
public dynamic WebData { get; set; }
```

##### Property Value

| Type | Description |
| --- | --- |
| System.Object |     |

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