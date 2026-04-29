# StringExtensions

# Class StringExtensions

###### **Namespace**: [CorUtils](CorUtils.html)

###### **Assembly**: CorUtils.dll

##### Syntax

```
public static class StringExtensions
```

### Methods

#### AsNotNull(String)

转成非null

##### Declaration

```
public static string AsNotNull(this string s)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | s   |     |

##### Returns

| Type | Description |
| --- | --- |
| System.String |     |

#### Contains(String, IEnumerable&lt;String&gt;, Boolean)

检测字符串中是否包含列表中的关键词

##### Declaration

```
public static bool Contains(this string s, IEnumerable<string> keys, bool ignoreCase = true)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | s   | 源字符串 |
| System.Collections.Generic.IEnumerable&lt;System.String&gt; | keys | 关键词列表 |
| System.Boolean | ignoreCase | 忽略大小写 |

##### Returns

| Type | Description |
| --- | --- |
| System.Boolean |     |

#### ContainsSymbol(String, String\[\])

判断是否包含符号

##### Declaration

```
public static bool ContainsSymbol(this string str, params string[] symbols)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | str |     |
| System.String\[\] | symbols |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Boolean |     |

#### CreateShortToken(String, Byte)

生成唯一短字符串

##### Declaration

```
public static string CreateShortToken(this string str, byte chars = 36)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | str |     |
| System.Byte | chars | 可用字符数数量，0-9,a-z,A-Z |

##### Returns

| Type | Description |
| --- | --- |
| System.String |     |

#### EndsWith(String, String\[\], Boolean)

检测字符串中是否以列表中的关键词结尾

##### Declaration

```
public static bool EndsWith(this string s, string[] keys, bool ignoreCase = true)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | s   | 源字符串 |
| System.String\[\] | keys | 关键词列表 |
| System.Boolean | ignoreCase | 忽略大小写 |

##### Returns

| Type | Description |
| --- | --- |
| System.Boolean |     |

#### FromBinary(String, Byte)

任意进制转十进制

##### Declaration

```
public static long FromBinary(this string str, byte base)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | str |     |
| System.Byte | base | 进制  |

##### Returns

| Type | Description |
| --- | --- |
| System.Int64 |     |

#### FromBinaryBig(String, Byte)

任意进制转大数十进制

##### Declaration

```
public static BigInteger FromBinaryBig(this string str, byte base)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | str |     |
| System.Byte | base | 进制  |

##### Returns

| Type | Description |
| --- | --- |
| System.Numerics.BigInteger |     |

#### IfNullOrEmpty(String, Func&lt;String&gt;)

转成非null

##### Declaration

```
public static string IfNullOrEmpty(this string s, Func<string> valueFactory)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | s   |     |
| System.Func&lt;System.String&gt; | valueFactory | 为空时的替换值函数 |

##### Returns

| Type | Description |
| --- | --- |
| System.String |     |

#### IfNullOrEmpty(String, String)

转成非null

##### Declaration

```
public static string IfNullOrEmpty(this string s, string value)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | s   |     |
| System.String | value | 为空时的替换值 |

##### Returns

| Type | Description |
| --- | --- |
| System.String |     |

#### IpAddressInRange(String, String, String)

判断IP地址在不在某个IP地址段

##### Declaration

```
public static bool IpAddressInRange(this string input, string begin, string ends)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | input | 需要判断的IP地址 |
| System.String | begin | 起始地址 |
| System.String | ends | 结束地址 |

##### Returns

| Type | Description |
| --- | --- |
| System.Boolean |     |

#### IPToID(String)

IP地址转换成数字

##### Declaration

```
public static uint IPToID(this string addr)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | addr | IP地址 |

##### Returns

| Type | Description |
| --- | --- |
| System.UInt32 | 数字,输入无效IP地址返回0 |

#### IsExternalAddress(String)

判断url是否是外部地址

##### Declaration

```
public static bool IsExternalAddress(this string url)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | url |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Boolean |     |

#### IsNullOrEmpty(String)

判断字符串是否为空或""

##### Declaration

```
public static bool IsNullOrEmpty(this string s)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | s   |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Boolean |     |

#### IsPrivateIP(String)

判断IP是否是私有地址

##### Declaration

```
public static bool IsPrivateIP(this string ip)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | ip  |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Boolean |     |

#### Join(IEnumerable&lt;String&gt;, String, Boolean)

##### Declaration

```
public static string Join(this IEnumerable<string> strs, string separate = ", ", bool removeEmptyEntry = false)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;System.String&gt; | strs |     |
| System.String | separate |     |
| System.Boolean | removeEmptyEntry |     |

##### Returns

| Type | Description |
| --- | --- |
| System.String |     |

#### Join&lt;T&gt;(IEnumerable&lt;T&gt;, String, Boolean)

##### Declaration

```
public static string Join<T>(this IEnumerable<T> strs, string separate = ", ", bool removeEmptyEntry = false)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;T&gt; | strs |     |
| System.String | separate |     |
| System.Boolean | removeEmptyEntry |     |

##### Returns

| Type | Description |
| --- | --- |
| System.String |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### Mask(String, Char)

字符串掩码

##### Declaration

```
public static string Mask(this string s, char mask = '*')
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | s   | 字符串 |
| System.Char | mask | 掩码符 |

##### Returns

| Type | Description |
| --- | --- |
| System.String |     |

#### MaskEmail(String, Char)

邮箱掩码

##### Declaration

```
public static string MaskEmail(this string s, char mask = '*')
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | s   | 邮箱  |
| System.Char | mask | 掩码  |

##### Returns

| Type | Description |
| --- | --- |
| System.String |     |

#### MatchCNPatentNumber(String)

中国专利申请号（授权以后就是专利号）由两种组成 2003年9月30号以前的9位（不带校验位是8号），校验位之前可能还会有一个点，例如：00262311, 002623110 或 00262311.0 2003年10月1号以后的13位（不带校验位是12号），校验位之前可能还会有一个点，例如：200410018477, 2004100184779 或200410018477.9 http://www.sipo.gov.cn/docs/pub/old/wxfw/zlwxxxggfw/hlwzljsxt/hlwzljsxtsyzn/201507/P020150713610193194682.pdf 上面的文档中均不包括校验算法，但是下面的校验算法没有问题

##### Declaration

```
public static bool MatchCNPatentNumber(this string patnum)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | patnum | 源字符串 |

##### Returns

| Type | Description |
| --- | --- |
| System.Boolean | 是否匹配成功 |

#### MatchEmail(String, Boolean)

匹配Email

##### Declaration

```
public static (bool isMatch, Match match) MatchEmail(this string s, bool valid = false)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | s   | 源字符串 |
| System.Boolean | valid | 是否验证有效性 |

##### Returns

| Type | Description |
| --- | --- |
| System.ValueTuple&lt;System.Boolean, System.Text.RegularExpressions.Match&gt; | 匹配对象；是否匹配成功，若返回true，则会得到一个Match对象，否则为null |

#### MatchEmailAsync(String, Boolean)

匹配Email

##### Declaration

```
public static async Task<(bool isMatch, Match match)> MatchEmailAsync(this string s, bool valid = false)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | s   | 源字符串 |
| System.Boolean | valid | 是否验证有效性 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.ValueTuple<System.Boolean, System.Text.RegularExpressions.Match&gt;> | 匹配对象；是否匹配成功，若返回true，则会得到一个Match对象，否则为null |

#### MatchIdentifyCard(String)

根据GB11643-1999标准权威校验中国身份证号码的合法性

##### Declaration

```
public static bool MatchIdentifyCard(this string s)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | s   | 源字符串 |

##### Returns

| Type | Description |
| --- | --- |
| System.Boolean | 是否匹配成功 |

#### MatchInetAddress(String)

校验IP地址的正确性，同时支持IPv4和IPv6

##### Declaration

```
public static bool MatchInetAddress(this string s)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | s   | 源字符串 |

##### Returns

| Type | Description |
| --- | --- |
| System.Boolean | 是否匹配成功 |

#### MatchInetAddress(String, out Boolean)

校验IP地址的正确性，同时支持IPv4和IPv6

##### Declaration

```
public static IPAddress MatchInetAddress(this string s, out bool isMatch)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | s   | 源字符串 |
| System.Boolean | isMatch | 是否匹配成功，若返回true，则会得到一个Match对象，否则为null |

##### Returns

| Type | Description |
| --- | --- |
| System.Net.IPAddress | 匹配对象 |

#### MatchPhoneNumber(String)

匹配手机号码

##### Declaration

```
public static bool MatchPhoneNumber(this string s)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | s   | 源字符串 |

##### Returns

| Type | Description |
| --- | --- |
| System.Boolean | 是否匹配成功 |

#### MatchPhoneNumber(String, out Boolean)

匹配手机号码

##### Declaration

```
public static Match MatchPhoneNumber(this string s, out bool isMatch)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | s   | 源字符串 |
| System.Boolean | isMatch | 是否匹配成功，若返回true，则会得到一个Match对象，否则为null |

##### Returns

| Type | Description |
| --- | --- |
| System.Text.RegularExpressions.Match | 匹配对象 |

#### MatchUrl(String)

匹配完整格式的URL

##### Declaration

```
public static bool MatchUrl(this string s)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | s   | 源字符串 |

##### Returns

| Type | Description |
| --- | --- |
| System.Boolean | 是否匹配成功 |

#### MatchUrl(String, out Boolean)

匹配完整格式的URL

##### Declaration

```
public static Uri MatchUrl(this string s, out bool isMatch)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | s   | 源字符串 |
| System.Boolean | isMatch | 是否匹配成功，若返回true，则会得到一个Match对象，否则为null |

##### Returns

| Type | Description |
| --- | --- |
| System.Uri | 匹配对象 |

#### RegexMatch(String, String, Boolean)

检测字符串中是否包含列表中的关键词

##### Declaration

```
public static bool RegexMatch(this string s, string regex, bool ignoreCase = true)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | s   | 源字符串 |
| System.String | regex | 关键词列表 |
| System.Boolean | ignoreCase | 忽略大小写 |

##### Returns

| Type | Description |
| --- | --- |
| System.Boolean |     |

#### RegexMatch(String, Regex)

检测字符串中是否包含列表中的关键词

##### Declaration

```
public static bool RegexMatch(this string s, Regex regex)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | s   | 源字符串 |
| System.Text.RegularExpressions.Regex | regex | 关键词列表 |

##### Returns

| Type | Description |
| --- | --- |
| System.Boolean |     |

#### Replace(String, Regex, String)

根据正则替换

##### Declaration

```
public static string Replace(this string input, Regex regex, string replacement)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | input |     |
| System.Text.RegularExpressions.Regex | regex | 正则表达式 |
| System.String | replacement | 新内容 |

##### Returns

| Type | Description |
| --- | --- |
| System.String |     |

#### Take(String, Int32)

取字符串前{length}个字

##### Declaration

```
public static string Take(this string s, int length)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | s   |     |
| System.Int32 | length |     |

##### Returns

| Type | Description |
| --- | --- |
| System.String |     |

#### ToByteArray(String)

转换成字节数组

##### Declaration

```
public static byte[] ToByteArray(this string this)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | this |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Byte\[\] |     |

#### ToDateTime(String)

字符串转时间

##### Declaration

```
public static DateTime ToDateTime(this string value)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | value |     |

##### Returns

| Type | Description |
| --- | --- |
| System.DateTime |     |

#### ToGuid(String)

字符串转Guid

##### Declaration

```
public static Guid ToGuid(this string s)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | s   |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Guid |     |