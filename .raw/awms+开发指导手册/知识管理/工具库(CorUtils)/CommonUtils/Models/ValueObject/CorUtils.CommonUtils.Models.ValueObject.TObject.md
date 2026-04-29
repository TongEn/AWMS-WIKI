# CorUtils.CommonUtils.Models.ValueObject.TObject

﻿

Toggle navigation

![](../logo.svg)

- 

[Show / Hide Table of Contents](#sidetoggle)

# Class TObject

##### Inheritance

System.Object

[ValueObject](CorUtils.CommonUtils.Models.ValueObject.ValueObject.html)

TObject

##### Inherited Members

[ValueObject.EqualOperator(ValueObject, ValueObject)](CorUtils.CommonUtils.Models.ValueObject.ValueObject.html#CorUtils_CommonUtils_Models_ValueObject_ValueObject_EqualOperator_CorUtils_CommonUtils_Models_ValueObject_ValueObject_CorUtils_CommonUtils_Models_ValueObject_ValueObject_)

[ValueObject.NotEqualOperator(ValueObject, ValueObject)](CorUtils.CommonUtils.Models.ValueObject.ValueObject.html#CorUtils_CommonUtils_Models_ValueObject_ValueObject_NotEqualOperator_CorUtils_CommonUtils_Models_ValueObject_ValueObject_CorUtils_CommonUtils_Models_ValueObject_ValueObject_)

[ValueObject.Equals(Object)](CorUtils.CommonUtils.Models.ValueObject.ValueObject.html#CorUtils_CommonUtils_Models_ValueObject_ValueObject_Equals_System_Object_)

[ValueObject.GetHashCode()](CorUtils.CommonUtils.Models.ValueObject.ValueObject.html#CorUtils_CommonUtils_Models_ValueObject_ValueObject_GetHashCode)

[ValueObject.GetCopy()](CorUtils.CommonUtils.Models.ValueObject.ValueObject.html#CorUtils_CommonUtils_Models_ValueObject_ValueObject_GetCopy)

System.Object.Equals(System.Object, System.Object)

System.Object.GetType()

System.Object.MemberwiseClone()

System.Object.ReferenceEquals(System.Object, System.Object)

System.Object.ToString()

###### **Namespace**: [CorUtils.CommonUtils.Models.ValueObject](CorUtils.CommonUtils.Models.ValueObject.html)

###### **Assembly**: CorUtils.dll

##### Syntax

```
public class TObject : ValueObject
```

### Constructors

#### TObject(Int32, String, String, String, String)

##### Declaration

```
public TObject(int type, string id, string no, string name, string unit)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Int32 | type |     |
| System.String | id  |     |
| System.String | no  |     |
| System.String | name |     |
| System.String | unit |     |

#### TObject(String, String, String, String)

##### Declaration

```
public TObject(string id, string no, string name, string unit)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | id  |     |
| System.String | no  |     |
| System.String | name |     |
| System.String | unit |     |

### Properties

#### I_TOBJECTTYPE

类型:1(商品) 2（其他）

##### Declaration

```
public int I_TOBJECTTYPE { get; }
```

##### Property Value

| Type | Description |
| --- | --- |
| System.Int32 |     |

#### N_TOBJECTNAME

##### Declaration

```
public String N_TOBJECTNAME { get; }
```

##### Property Value

| Type | Description |
| --- | --- |
| String |     |

#### N_TOBJECTUNIT

##### Declaration

```
public String N_TOBJECTUNIT { get; }
```

##### Property Value

| Type | Description |
| --- | --- |
| String |     |

#### S_TOBJECTID

##### Declaration

```
public String S_TOBJECTID { get; }
```

##### Property Value

| Type | Description |
| --- | --- |
| String |     |

#### S_TOBJECTNO

##### Declaration

```
public String S_TOBJECTNO { get; }
```

##### Property Value

| Type | Description |
| --- | --- |
| String |     |

### Methods

#### GetEqualityComponents()

##### Declaration

```
protected override IEnumerable<object> GetEqualityComponents()
```

##### Returns

| Type | Description |
| --- | --- |
| IEnumerable&lt;System.Object&gt; |     |

##### Overrides

[ValueObject.GetEqualityComponents()](CorUtils.CommonUtils.Models.ValueObject.ValueObject.html#CorUtils_CommonUtils_Models_ValueObject_ValueObject_GetEqualityComponents)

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