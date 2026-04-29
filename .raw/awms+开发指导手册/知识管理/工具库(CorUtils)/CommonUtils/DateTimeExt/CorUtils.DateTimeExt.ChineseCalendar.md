# CorUtils.DateTimeExt.ChineseCalendar

﻿

Toggle navigation

![](../logo.svg)

- 

[Show / Hide Table of Contents](#sidetoggle)

# Class ChineseCalendar

中国农历类 支持 1900.1.31日起至 2069.12.31日止的数据

##### Inheritance

System.Object

ChineseCalendar

##### Inherited Members

System.Object.Equals(System.Object)

System.Object.Equals(System.Object, System.Object)

System.Object.GetHashCode()

System.Object.GetType()

System.Object.MemberwiseClone()

System.Object.ReferenceEquals(System.Object, System.Object)

System.Object.ToString()

###### **Namespace**: [CorUtils.DateTimeExt](CorUtils.DateTimeExt.html)

###### **Assembly**: CorUtils.dll

##### Syntax

```
public class ChineseCalendar
```

##### **Remarks**

本程序使用数据来源于网上的万年历查询，并综合了一些其它数据

### Constructors

#### ChineseCalendar(in DateTime)

用一个标准的公历日期来初使化

##### Declaration

```
public ChineseCalendar(in DateTime dt)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.DateTime | dt  |     |

#### ChineseCalendar(Int32, Int32, Int32, Boolean)

用农历的日期来初使化

##### Declaration

```
public ChineseCalendar(int cy, int cm, int cd, bool leapMonthFlag)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Int32 | cy  | 农历年 |
| System.Int32 | cm  | 农历月 |
| System.Int32 | cd  | 农历日 |
| System.Boolean | leapMonthFlag | 闰月标志 |

### Properties

#### Animal

计算属相的索引，注意虽然属相是以农历年来区别的，但是目前在实际使用中是按公历来计算的 鼠年为1,其它类推

##### Declaration

```
public int Animal { get; }
```

##### Property Value

| Type | Description |
| --- | --- |
| System.Int32 |     |

#### AnimalString

取属相字符串

##### Declaration

```
public string AnimalString { get; }
```

##### Property Value

| Type | Description |
| --- | --- |
| System.String |     |

#### ChineseCalendarHoliday

计算中国农历节日

##### Declaration

```
public string ChineseCalendarHoliday { get; }
```

##### Property Value

| Type | Description |
| --- | --- |
| System.String |     |

#### ChineseConstellation

28星宿计算

##### Declaration

```
public string ChineseConstellation { get; }
```

##### Property Value

| Type | Description |
| --- | --- |
| System.String |     |

#### ChineseDateString

取农历日期表示法：农历一九九七年正月初五

##### Declaration

```
public string ChineseDateString { get; }
```

##### Property Value

| Type | Description |
| --- | --- |
| System.String |     |

#### ChineseDay

农历日

##### Declaration

```
public int ChineseDay { get; }
```

##### Property Value

| Type | Description |
| --- | --- |
| System.Int32 |     |

#### ChineseDayString

农历日中文表示

##### Declaration

```
public string ChineseDayString { get; }
```

##### Property Value

| Type | Description |
| --- | --- |
| System.String |     |

#### ChineseHour

时辰

##### Declaration

```
public string ChineseHour { get; }
```

##### Property Value

| Type | Description |
| --- | --- |
| System.String |     |

#### ChineseMonth

农历的月份

##### Declaration

```
public int ChineseMonth { get; }
```

##### Property Value

| Type | Description |
| --- | --- |
| System.Int32 |     |

#### ChineseMonthString

农历月份字符串

##### Declaration

```
public string ChineseMonthString { get; }
```

##### Property Value

| Type | Description |
| --- | --- |
| System.String |     |

#### ChineseTwentyFourDay

定气法计算二十四节气,二十四节气是按地球公转来计算的，并非是阴历计算的

##### Declaration

```
public string ChineseTwentyFourDay { get; }
```

##### Property Value

| Type | Description |
| --- | --- |
| System.String |     |

##### Remarks

节气的定法有两种。古代历法采用的称为"恒气"，即按时间把一年等分为24份， 每一节气平均得15天有余，所以又称"平气"。现代农历采用的称为"定气"，即 按地球在轨道上的位置为标准，一周360°，两节气之间相隔15°。由于冬至时地 球位于近日点附近，运动速度较快，因而太阳在黄道上移动15°的时间不到15天。 夏至前后的情况正好相反，太阳在黄道上移动较慢，一个节气达16天之多。采用 定气时可以保证春、秋两分必然在昼夜平分的那两天。

#### ChineseTwentyFourNextDay

当前日期后一个最近节气

##### Declaration

```
public string ChineseTwentyFourNextDay { get; }
```

##### Property Value

| Type | Description |
| --- | --- |
| System.String |     |

#### ChineseTwentyFourPrevDay

当前日期前一个最近节气

##### Declaration

```
public string ChineseTwentyFourPrevDay { get; }
```

##### Property Value

| Type | Description |
| --- | --- |
| System.String |     |

#### ChineseYear

取农历年份

##### Declaration

```
public int ChineseYear { get; }
```

##### Property Value

| Type | Description |
| --- | --- |
| System.Int32 |     |

#### ChineseYearString

取农历年字符串如，一九九七年

##### Declaration

```
public string ChineseYearString { get; }
```

##### Property Value

| Type | Description |
| --- | --- |
| System.String |     |

#### Constellation

计算指定日期的星座序号

##### Declaration

```
public string Constellation { get; }
```

##### Property Value

| Type | Description |
| --- | --- |
| System.String |     |

#### CustomHolidays

自定义的节假日

##### Declaration

```
public static Dictionary<DateTime, string> CustomHolidays { get; }
```

##### Property Value

| Type | Description |
| --- | --- |
| System.Collections.Generic.Dictionary&lt;System.DateTime, System.String&gt; |     |

#### CustomWorkDays

自定义的工作日

##### Declaration

```
public static HashSet<DateTime> CustomWorkDays { get; }
```

##### Property Value

| Type | Description |
| --- | --- |
| System.Collections.Generic.HashSet&lt;System.DateTime&gt; |     |

#### Date

取对应的公历日期

##### Declaration

```
public DateTime Date { get; set; }
```

##### Property Value

| Type | Description |
| --- | --- |
| System.DateTime |     |

#### DateHoliday

按公历日计算的节日

##### Declaration

```
public string DateHoliday { get; }
```

##### Property Value

| Type | Description |
| --- | --- |
| System.String |     |

#### DateString

公历日期中文表示法 如一九九七年七月一日

##### Declaration

```
public string DateString { get; }
```

##### Property Value

| Type | Description |
| --- | --- |
| System.String |     |

#### GanZhiDateString

取当前日期的干支表示法如 甲子年乙丑月丙庚日

##### Declaration

```
public string GanZhiDateString { get; }
```

##### Property Value

| Type | Description |
| --- | --- |
| System.String |     |

#### GanZhiDayString

取干支日表示法

##### Declaration

```
public string GanZhiDayString { get; }
```

##### Property Value

| Type | Description |
| --- | --- |
| System.String |     |

#### GanZhiMonthString

取干支的月表示字符串，注意农历的闰月不记干支

##### Declaration

```
public string GanZhiMonthString { get; }
```

##### Property Value

| Type | Description |
| --- | --- |
| System.String |     |

#### GanZhiYearString

取农历年的干支表示法如 乙丑年

##### Declaration

```
public string GanZhiYearString { get; }
```

##### Property Value

| Type | Description |
| --- | --- |
| System.String |     |

#### IsChineseLeapMonth

是否闰月

##### Declaration

```
public bool IsChineseLeapMonth { get; }
```

##### Property Value

| Type | Description |
| --- | --- |
| System.Boolean |     |

#### IsChineseLeapYear

当年是否有闰月

##### Declaration

```
public bool IsChineseLeapYear { get; }
```

##### Property Value

| Type | Description |
| --- | --- |
| System.Boolean |     |

#### IsHoliday

今天是否是假期

##### Declaration

```
public bool IsHoliday { get; }
```

##### Property Value

| Type | Description |
| --- | --- |
| System.Boolean |     |

#### IsLeapYear

当前是否公历闰年

##### Declaration

```
public bool IsLeapYear { get; }
```

##### Property Value

| Type | Description |
| --- | --- |
| System.Boolean |     |

#### IsWorkDay

今天是否是工作日

##### Declaration

```
public bool IsWorkDay { get; }
```

##### Property Value

| Type | Description |
| --- | --- |
| System.Boolean |     |

#### NextDay

取下一天

##### Declaration

```
public ChineseCalendar NextDay { get; }
```

##### Property Value

| Type | Description |
| --- | --- |
| [ChineseCalendar](CorUtils.DateTimeExt.ChineseCalendar.html) |     |

#### PervDay

取前一天

##### Declaration

```
public ChineseCalendar PervDay { get; }
```

##### Property Value

| Type | Description |
| --- | --- |
| [ChineseCalendar](CorUtils.DateTimeExt.ChineseCalendar.html) |     |

#### Today

农历今天

##### Declaration

```
public static ChineseCalendar Today { get; }
```

##### Property Value

| Type | Description |
| --- | --- |
| [ChineseCalendar](CorUtils.DateTimeExt.ChineseCalendar.html) |     |

#### WeekDay

取星期几

##### Declaration

```
public DayOfWeek WeekDay { get; }
```

##### Property Value

| Type | Description |
| --- | --- |
| System.DayOfWeek |     |

#### WeekDayHoliday

按某月第几周第几日计算的节日

##### Declaration

```
public string WeekDayHoliday { get; }
```

##### Property Value

| Type | Description |
| --- | --- |
| System.String |     |

#### WeekDayStr

周几的字符

##### Declaration

```
public string WeekDayStr { get; }
```

##### Property Value

| Type | Description |
| --- | --- |
| System.String |     |

### Methods

#### AddDays(Int32)

取下n天

##### Declaration

```
public ChineseCalendar AddDays(int days)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Int32 | days |     |

##### Returns

| Type | Description |
| --- | --- |
| [ChineseCalendar](CorUtils.DateTimeExt.ChineseCalendar.html) |     |

#### AddMonths(Int32)

加n月

##### Declaration

```
public ChineseCalendar AddMonths(int months)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Int32 | months |     |

##### Returns

| Type | Description |
| --- | --- |
| [ChineseCalendar](CorUtils.DateTimeExt.ChineseCalendar.html) |     |

#### AddWorkDays(Int32)

取下n天

##### Declaration

```
public ChineseCalendar AddWorkDays(int days)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Int32 | days |     |

##### Returns

| Type | Description |
| --- | --- |
| [ChineseCalendar](CorUtils.DateTimeExt.ChineseCalendar.html) |     |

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