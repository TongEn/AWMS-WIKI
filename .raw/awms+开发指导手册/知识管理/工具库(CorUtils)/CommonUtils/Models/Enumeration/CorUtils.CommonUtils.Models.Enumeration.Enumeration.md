# CorUtils.CommonUtils.Models.Enumeration.Enumeration

﻿

Toggle navigation

![](../logo.svg)

- 

[Show / Hide Table of Contents](#sidetoggle)

# Class Enumeration

##### Inheritance

System.Object

Enumeration

[AreaType](CorUtils.CommonUtils.Models.Enumeration.AreaType.html)

[CreateType](CorUtils.CommonUtils.Models.Enumeration.CreateType.html)

[EventName](CorUtils.CommonUtils.Models.Enumeration.EventName.html)

[IndtNo](CorUtils.CommonUtils.Models.Enumeration.IndtNo.html)

[InputType](CorUtils.CommonUtils.Models.Enumeration.InputType.html)

[PackingType](CorUtils.CommonUtils.Models.Enumeration.PackingType.html)

[Shelf](CorUtils.CommonUtils.Models.Enumeration.Shelf.html)

[SpaceType](CorUtils.CommonUtils.Models.Enumeration.SpaceType.html)

[Temperature](CorUtils.CommonUtils.Models.Enumeration.Temperature.html)

###### **Namespace**: [CorUtils.CommonUtils.Models.Enumeration](CorUtils.CommonUtils.Models.Enumeration.html)

###### **Assembly**: CorUtils.dll

##### Syntax

```
public abstract class Enumeration : IComparable
```

### Constructors

#### Enumeration(Int32, String)

##### Declaration

```
protected Enumeration(int id, string name)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Int32 | id  |     |
| System.String | name |     |

### Properties

#### Id

##### Declaration

```
public int Id { get; }
```

##### Property Value

| Type | Description |
| --- | --- |
| System.Int32 |     |

#### Name

##### Declaration

```
public string Name { get; }
```

##### Property Value

| Type | Description |
| --- | --- |
| System.String |     |

### Methods

#### AbsoluteDifference(Enumeration, Enumeration)

##### Declaration

```
public static int AbsoluteDifference(Enumeration firstValue, Enumeration secondValue)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| [Enumeration](CorUtils.CommonUtils.Models.Enumeration.Enumeration.html) | firstValue |     |
| [Enumeration](CorUtils.CommonUtils.Models.Enumeration.Enumeration.html) | secondValue |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Int32 |     |

#### CompareTo(Object)

##### Declaration

```
public int CompareTo(object other)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Object | other |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Int32 |     |

#### Equals(Object)

##### Declaration

```
public override bool Equals(object obj)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Object | obj |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Boolean |     |

#### FromDisplayName&lt;T&gt;(String)

##### Declaration

```
public static T FromDisplayName<T>(string displayName)
    where T : Enumeration
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | displayName |     |

##### Returns

| Type | Description |
| --- | --- |
| T   |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### FromValue&lt;T&gt;(Int32)

##### Declaration

```
public static T FromValue<T>(int value)
    where T : Enumeration
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Int32 | value |     |

##### Returns

| Type | Description |
| --- | --- |
| T   |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### GetAll&lt;T&gt;()

##### Declaration

```
public static IEnumerable<T> GetAll<T>()
    where T : Enumeration
```

##### Returns

| Type | Description |
| --- | --- |
| IEnumerable&lt;T&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### GetHashCode()

##### Declaration

```
public override int GetHashCode()
```

##### Returns

| Type | Description |
| --- | --- |
| System.Int32 |     |

#### ToString()

##### Declaration

```
public override string ToString()
```

##### Returns

| Type | Description |
| --- | --- |
| System.String |     |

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