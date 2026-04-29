# CorUtils.DateTimeExt.DateUtil

﻿

Toggle navigation

![](../logo.svg)

- 

[Show / Hide Table of Contents](#sidetoggle)

# Class DateUtil

日期操作工具类

##### Inheritance

System.Object

DateUtil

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
public static class DateUtil
```

### Methods

#### DateDiff(in DateTime, in DateTime)

返回时间差

##### Declaration

```
public static string DateDiff(this in DateTime dateTime1, in DateTime dateTime2)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.DateTime | dateTime1 | 时间1 |
| System.DateTime | dateTime2 | 时间2 |

##### Returns

| Type | Description |
| --- | --- |
| System.String | 时间差 |

#### FromSeconds(Double)

convert seconds back a DateTime

##### Declaration

```
public static DateTime FromSeconds(double seconds)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Double | seconds |     |

##### Returns

| Type | Description |
| --- | --- |
| System.DateTime |     |

#### GetDateString(in DateTime)

获得8位时间整型数字

##### Declaration

```
public static string GetDateString(this in DateTime dt)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.DateTime | dt  | 当前的日期时间对象 |

##### Returns

| Type | Description |
| --- | --- |
| System.String | 8位时间整型数字 |

#### GetDateTime(in DateTime, Int32)

返回相对于当前时间的相对天数

##### Declaration

```
public static string GetDateTime(this in DateTime dt, int relativeday)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.DateTime | dt  |     |
| System.Int32 | relativeday | 相对天数 |

##### Returns

| Type | Description |
| --- | --- |
| System.String |     |

#### GetDateTimeF(in DateTime)

返回标准时间格式string

##### Declaration

```
public static string GetDateTimeF(this in DateTime dt)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.DateTime | dt  |     |

##### Returns

| Type | Description |
| --- | --- |
| System.String |     |

#### GetDaysOfMonth(DateTime, Int32, Int32)

本月有多少天

##### Declaration

```
public static int GetDaysOfMonth(this DateTime _, int iYear, int month)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.DateTime | _   |     |
| System.Int32 | iYear | 年   |
| System.Int32 | month | 月   |

##### Returns

| Type | Description |
| --- | --- |
| System.Int32 | 天数  |

#### GetDaysOfMonth(in DateTime)

本月有多少天

##### Declaration

```
public static int GetDaysOfMonth(this in DateTime dt)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.DateTime | dt  | 日期  |

##### Returns

| Type | Description |
| --- | --- |
| System.Int32 | 天数  |

#### GetDaysOfYear(DateTime, Int32)

返回本年有多少天

##### Declaration

```
public static int GetDaysOfYear(this DateTime _, int iYear)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.DateTime | _   |     |
| System.Int32 | iYear | 年份  |

##### Returns

| Type | Description |
| --- | --- |
| System.Int32 | 本年的天数 |

#### GetDaysOfYear(in DateTime)

本年有多少天

##### Declaration

```
public static int GetDaysOfYear(this in DateTime dt)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.DateTime | dt  | 日期  |

##### Returns

| Type | Description |
| --- | --- |
| System.Int32 | 本天在当年的天数 |

#### GetDiffTime(in DateTime, in DateTime)

计算2个时间差

##### Declaration

```
public static string GetDiffTime(this in DateTime beginTime, in DateTime endTime)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.DateTime | beginTime | 开始时间 |
| System.DateTime | endTime | 结束时间 |

##### Returns

| Type | Description |
| --- | --- |
| System.String | 时间差 |

#### GetMonthLastDate(DateTime, Int32, Int32)

返回某年某月最后一天

##### Declaration

```
public static int GetMonthLastDate(this DateTime _, int year, int month)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.DateTime | _   |     |
| System.Int32 | year | 年份  |
| System.Int32 | month | 月份  |

##### Returns

| Type | Description |
| --- | --- |
| System.Int32 | 日   |

#### GetTimeDelay(in DateTime, DateTime)

获得一段时间内有多少小时

##### Declaration

```
public static string GetTimeDelay(this in DateTime dtStar, DateTime dtEnd)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.DateTime | dtStar | 起始时间 |
| System.DateTime | dtEnd | 终止时间 |

##### Returns

| Type | Description |
| --- | --- |
| System.String | 小时差 |

#### GetTotalDays(in DateTime)

获取该时间相对于1970-01-01T00:00:00Z的天数

##### Declaration

```
public static double GetTotalDays(this in DateTime dt)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.DateTime | dt  |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Double |     |

#### GetTotalHours(in DateTime)

获取该时间相对于1970-01-01T00:00:00Z的小时数

##### Declaration

```
public static double GetTotalHours(this in DateTime dt)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.DateTime | dt  |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Double |     |

#### GetTotalMicroseconds(in DateTime)

获取该时间相对于1970-01-01T00:00:00Z的微秒时间戳

##### Declaration

```
public static long GetTotalMicroseconds(this in DateTime dt)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.DateTime | dt  |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Int64 |     |

#### GetTotalMilliseconds(in DateTime)

获取该时间相对于1970-01-01T00:00:00Z的毫秒数

##### Declaration

```
public static long GetTotalMilliseconds(this in DateTime dt)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.DateTime | dt  |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Int64 |     |

#### GetTotalMinutes(in DateTime)

获取该时间相对于1970-01-01T00:00:00Z的分钟数

##### Declaration

```
public static double GetTotalMinutes(this in DateTime dt)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.DateTime | dt  |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Double |     |

#### GetTotalNanoseconds(in DateTime)

获取该时间相对于1970-01-01T00:00:00Z的纳秒时间戳

##### Declaration

```
public static long GetTotalNanoseconds(this in DateTime dt)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.DateTime | dt  |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Int64 |     |

#### GetTotalSeconds(in DateTime)

获取该时间相对于1970-01-01T00:00:00Z的秒数

##### Declaration

```
public static long GetTotalSeconds(this in DateTime dt)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.DateTime | dt  |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Int64 |     |

#### GetWeekAmount(DateTime, Int32)

获取某一年有多少周

##### Declaration

```
public static int GetWeekAmount(this DateTime _, int year)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.DateTime | _   |     |
| System.Int32 | year | 年份  |

##### Returns

| Type | Description |
| --- | --- |
| System.Int32 | 该年周数 |

#### GetWeekNameOfDay(in DateTime)

返回当前日期的星期名称

##### Declaration

```
public static string GetWeekNameOfDay(this in DateTime idt)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.DateTime | idt | 日期  |

##### Returns

| Type | Description |
| --- | --- |
| System.String | 星期名称 |

#### GetWeekTime(DateTime, Int32, Int32, out DateTime, out DateTime)

得到一年中的某周的起始日和截止日 年 nYear 周数 nNumWeek 周始 out dtWeekStart 周终 out dtWeekeEnd

##### Declaration

```
public static void GetWeekTime(this DateTime _, int nYear, int nNumWeek, out DateTime dtWeekStart, out DateTime dtWeekeEnd)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.DateTime | _   |     |
| System.Int32 | nYear | 年份  |
| System.Int32 | nNumWeek | 第几周 |
| System.DateTime | dtWeekStart | 开始日期 |
| System.DateTime | dtWeekeEnd | 结束日期 |

#### GetWeekWorkTime(DateTime, Int32, Int32, out DateTime, out DateTime)

得到一年中的某周的起始日和截止日 周一到周五 工作日

##### Declaration

```
public static void GetWeekWorkTime(this DateTime _, int nYear, int nNumWeek, out DateTime dtWeekStart, out DateTime dtWeekeEnd)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.DateTime | _   |     |
| System.Int32 | nYear | 年份  |
| System.Int32 | nNumWeek | 第几周 |
| System.DateTime | dtWeekStart | 开始日期 |
| System.DateTime | dtWeekeEnd | 结束日期 |

#### In(in DateTime, DateTime, DateTime, RangeMode)

判断时间是否在区间内

##### Declaration

```
public static bool In(this in DateTime this, DateTime start, DateTime end, RangeMode mode = RangeMode.Close)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.DateTime | this |     |
| System.DateTime | start | 开始  |
| System.DateTime | end | 结束  |
| [RangeMode](CorUtils.DateTimeExt.RangeMode.html) | mode | 模式  |

##### Returns

| Type | Description |
| --- | --- |
| System.Boolean |     |

#### IsDateTime(String)

判断是否为合法日期，必须大于1800年1月1日

##### Declaration

```
public static bool IsDateTime(this string strDate)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | strDate | 输入日期字符串 |

##### Returns

| Type | Description |
| --- | --- |
| System.Boolean | True/False |

#### ReturnDateFormat(DateTime, Int32, out String, out String)

返回每月的第一天和最后一天

##### Declaration

```
public static void ReturnDateFormat(this DateTime _, int month, out string firstDay, out string lastDay)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.DateTime | _   |     |
| System.Int32 | month | 月份  |
| System.String | firstDay | 第一天 |
| System.String | lastDay | 最后一天 |

#### SetLocalTime(in DateTime)

设置本地计算机系统时间，仅支持Windows系统

##### Declaration

```
public static void SetLocalTime(this in DateTime dt)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.DateTime | dt  | DateTime对象 |

#### ToSeconds(in DateTime)

获取该时间相对于DateTime.MinValue的秒数

##### Declaration

```
public static double ToSeconds(this in DateTime dateTime)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.DateTime | dateTime |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Double |     |

#### WeekOfYear(in DateTime)

返回年度第几个星期 默认星期日是第一天

##### Declaration

```
public static int WeekOfYear(this in DateTime date)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.DateTime | date | 时间  |

##### Returns

| Type | Description |
| --- | --- |
| System.Int32 | 第几周 |

#### WeekOfYear(in DateTime, DayOfWeek)

返回年度第几个星期

##### Declaration

```
public static int WeekOfYear(this in DateTime date, DayOfWeek week)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.DateTime | date | 时间  |
| System.DayOfWeek | week | 一周的开始日期 |

##### Returns

| Type | Description |
| --- | --- |
| System.Int32 | 第几周 |

- 

##### In This Article

[Back to top](#top) Generated by **DocFX**