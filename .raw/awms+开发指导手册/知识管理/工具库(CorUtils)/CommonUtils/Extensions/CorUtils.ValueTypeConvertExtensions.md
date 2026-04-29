# CorUtils.ValueTypeConvertExtensions

﻿

Toggle navigation

![](../logo.svg)

- 

[Show / Hide Table of Contents](#sidetoggle)

# Class ValueTypeConvertExtensions

##### Inheritance

System.Object

ValueTypeConvertExtensions

##### Inherited Members

System.Object.Equals(System.Object)

System.Object.Equals(System.Object, System.Object)

System.Object.GetHashCode()

System.Object.GetType()

System.Object.MemberwiseClone()

System.Object.ReferenceEquals(System.Object, System.Object)

System.Object.ToString()

###### **Namespace**: [CorUtils](CorUtils.html)

###### **Assembly**: CorUtils.dll

##### Syntax

```
public static class ValueTypeConvertExtensions
```

### Methods

#### Round(ref Decimal, Int32)

保留小数

##### Declaration

```
public static decimal Round(this ref decimal num, int decimals)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Decimal | num |     |
| System.Int32 | decimals |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Decimal |     |

#### Round(ref Double, Int32)

保留小数

##### Declaration

```
public static double Round(this ref double num, int decimals)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Double | num |     |
| System.Int32 | decimals |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Double |     |

#### Round(ref Nullable&lt;Decimal&gt;, Int32)

保留小数

##### Declaration

```
public static decimal? Round(this ref decimal? num, int decimals)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Nullable&lt;System.Decimal&gt; | num |     |
| System.Int32 | decimals |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Nullable&lt;System.Decimal&gt; |     |

#### Round(ref Nullable&lt;Double&gt;, Int32)

保留小数

##### Declaration

```
public static double? Round(this ref double? num, int decimals)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Nullable&lt;System.Double&gt; | num |     |
| System.Int32 | decimals |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Nullable&lt;System.Double&gt; |     |

#### ToDecimal(Int32)

将int转换成decimal

##### Declaration

```
public static decimal ToDecimal(this int num)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Int32 | num | int类型 |

##### Returns

| Type | Description |
| --- | --- |
| System.Decimal | int类型 |

#### ToDecimal(String, Decimal)

字符串转decimal

##### Declaration

```
public static decimal ToDecimal(this string s, decimal defaultValue = 0M)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | s   | 源字符串 |
| System.Decimal | defaultValue | 转换失败的默认值 |

##### Returns

| Type | Description |
| --- | --- |
| System.Decimal | int类型的数字 |

#### ToDecimal(String, Int32, Decimal)

字符串转decimal

##### Declaration

```
public static decimal ToDecimal(this string s, int round, decimal defaultValue = 0M)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | s   | 源字符串 |
| System.Int32 | round | 小数位数 |
| System.Decimal | defaultValue | 转换失败的默认值 |

##### Returns

| Type | Description |
| --- | --- |
| System.Decimal | int类型的数字 |

#### ToDouble(Decimal)

转double

##### Declaration

```
public static double ToDouble(this decimal s)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Decimal | s   |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Double | double类型的数据 |

#### ToDouble(Int32)

将int转换成double

##### Declaration

```
public static double ToDouble(this int num)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Int32 | num | int类型 |

##### Returns

| Type | Description |
| --- | --- |
| System.Double | int类型 |

#### ToDouble(String, Double)

字符串转double

##### Declaration

```
public static double ToDouble(this string s, double defaultValue = 0)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | s   | 源字符串 |
| System.Double | defaultValue | 转换失败的默认值 |

##### Returns

| Type | Description |
| --- | --- |
| System.Double | double类型的数据 |

#### ToInt32(Decimal)

将double转换成int

##### Declaration

```
public static int ToInt32(this decimal num)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Decimal | num | double类型 |

##### Returns

| Type | Description |
| --- | --- |
| System.Int32 | int类型 |

#### ToInt32(Double)

将double转换成int

##### Declaration

```
public static int ToInt32(this double num)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Double | num | double类型 |

##### Returns

| Type | Description |
| --- | --- |
| System.Int32 | int类型 |

#### ToInt32(String, Int32)

字符串转int

##### Declaration

```
public static int ToInt32(this string s, int defaultValue = 0)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | s   | 源字符串 |
| System.Int32 | defaultValue | 转换失败的默认值 |

##### Returns

| Type | Description |
| --- | --- |
| System.Int32 | int类型的数字 |

#### ToInt64(String, Int64)

字符串转long

##### Declaration

```
public static long ToInt64(this string s, long defaultValue = 0L)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | s   | 源字符串 |
| System.Int64 | defaultValue | 转换失败的默认值 |

##### Returns

| Type | Description |
| --- | --- |
| System.Int64 | int类型的数字 |

- 

##### In This Article

[Back to top](#top) Generated by **DocFX**