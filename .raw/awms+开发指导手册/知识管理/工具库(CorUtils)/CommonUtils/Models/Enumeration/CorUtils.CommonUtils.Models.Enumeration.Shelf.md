# CorUtils.CommonUtils.Models.Enumeration.Shelf

﻿

Toggle navigation

![](../logo.svg)

- 

[Show / Hide Table of Contents](#sidetoggle)

# Class Shelf

##### Inheritance

System.Object

[Enumeration](CorUtils.CommonUtils.Models.Enumeration.Enumeration.html)

Shelf

##### Inherited Members

[Enumeration.Name](CorUtils.CommonUtils.Models.Enumeration.Enumeration.html#CorUtils_CommonUtils_Models_Enumeration_Enumeration_Name)

[Enumeration.Id](CorUtils.CommonUtils.Models.Enumeration.Enumeration.html#CorUtils_CommonUtils_Models_Enumeration_Enumeration_Id)

[Enumeration.ToString()](CorUtils.CommonUtils.Models.Enumeration.Enumeration.html#CorUtils_CommonUtils_Models_Enumeration_Enumeration_ToString)

[Enumeration.GetAll&lt;T&gt;()](CorUtils.CommonUtils.Models.Enumeration.Enumeration.html#CorUtils_CommonUtils_Models_Enumeration_Enumeration_GetAll__1)

[Enumeration.Equals(Object)](CorUtils.CommonUtils.Models.Enumeration.Enumeration.html#CorUtils_CommonUtils_Models_Enumeration_Enumeration_Equals_System_Object_)

[Enumeration.GetHashCode()](CorUtils.CommonUtils.Models.Enumeration.Enumeration.html#CorUtils_CommonUtils_Models_Enumeration_Enumeration_GetHashCode)

[Enumeration.AbsoluteDifference(Enumeration, Enumeration)](CorUtils.CommonUtils.Models.Enumeration.Enumeration.html#CorUtils_CommonUtils_Models_Enumeration_Enumeration_AbsoluteDifference_CorUtils_CommonUtils_Models_Enumeration_Enumeration_CorUtils_CommonUtils_Models_Enumeration_Enumeration_)

[Enumeration.FromValue&lt;T&gt;(Int32)](CorUtils.CommonUtils.Models.Enumeration.Enumeration.html#CorUtils_CommonUtils_Models_Enumeration_Enumeration_FromValue__1_System_Int32_)

[Enumeration.FromDisplayName&lt;T&gt;(String)](CorUtils.CommonUtils.Models.Enumeration.Enumeration.html#CorUtils_CommonUtils_Models_Enumeration_Enumeration_FromDisplayName__1_System_String_)

[Enumeration.CompareTo(Object)](CorUtils.CommonUtils.Models.Enumeration.Enumeration.html#CorUtils_CommonUtils_Models_Enumeration_Enumeration_CompareTo_System_Object_)

###### **Namespace**: [CorUtils.CommonUtils.Models.Enumeration](CorUtils.CommonUtils.Models.Enumeration.html)

###### **Assembly**: CorUtils.dll

##### Syntax

```
public class Shelf : Enumeration
```

### Constructors

#### Shelf(Int32, String)

##### Declaration

```
public Shelf(int id, string name)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Int32 | id  |     |
| System.String | name |     |

### Fields

#### Floor

平库

##### Declaration

```
public static Shelf Floor
```

##### Field Value

| Type | Description |
| --- | --- |
| [Shelf](CorUtils.CommonUtils.Models.Enumeration.Shelf.html) |     |

#### Flow

流利架

##### Declaration

```
public static Shelf Flow
```

##### Field Value

| Type | Description |
| --- | --- |
| [Shelf](CorUtils.CommonUtils.Models.Enumeration.Shelf.html) |     |

#### Heavy

重型料架

##### Declaration

```
public static Shelf Heavy
```

##### Field Value

| Type | Description |
| --- | --- |
| [Shelf](CorUtils.CommonUtils.Models.Enumeration.Shelf.html) |     |

#### Light

轻型料架

##### Declaration

```
public static Shelf Light
```

##### Field Value

| Type | Description |
| --- | --- |
| [Shelf](CorUtils.CommonUtils.Models.Enumeration.Shelf.html) |     |

#### Medium

中型料架

##### Declaration

```
public static Shelf Medium
```

##### Field Value

| Type | Description |
| --- | --- |
| [Shelf](CorUtils.CommonUtils.Models.Enumeration.Shelf.html) |     |

### Methods

#### From(Int32)

##### Declaration

```
public static Shelf From(int id)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Int32 | id  |     |

##### Returns

| Type | Description |
| --- | --- |
| [Shelf](CorUtils.CommonUtils.Models.Enumeration.Shelf.html) |     |

#### FromName(String)

##### Declaration

```
public static Shelf FromName(string name)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | name |     |

##### Returns

| Type | Description |
| --- | --- |
| [Shelf](CorUtils.CommonUtils.Models.Enumeration.Shelf.html) |     |

#### List()

##### Declaration

```
public static IEnumerable<Shelf> List()
```

##### Returns

| Type | Description |
| --- | --- |
| IEnumerable<[Shelf](CorUtils.CommonUtils.Models.Enumeration.Shelf.html)\> |     |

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