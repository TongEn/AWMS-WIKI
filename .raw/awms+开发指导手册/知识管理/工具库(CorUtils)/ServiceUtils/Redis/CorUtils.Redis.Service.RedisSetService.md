# CorUtils.Redis.Service.RedisSetService

﻿

Toggle navigation

![](../logo.svg)

- 

[Show / Hide Table of Contents](#sidetoggle)

# Class RedisSetService

Set：用哈希表来保持字符串的唯一性，没有先后顺序，存储一些集合性的数据 1.共同好友、二度好友 2.利用唯一性，可以统计访问网站的所有独立 IP

##### Inheritance

System.Object

[RedisHelper](CorUtils.Redis.RedisHelper.html)

RedisSetService

##### Inherited Members

[RedisHelper.CustomKey](CorUtils.Redis.RedisHelper.html#CorUtils_Redis_RedisHelper_CustomKey)

[RedisHelper.\_conn](CorUtils.Redis.RedisHelper.html#CorUtils_Redis_RedisHelper__conn)

[RedisHelper.redis](CorUtils.Redis.RedisHelper.html#CorUtils_Redis_RedisHelper_redis)

[RedisHelper.GetConnect()](CorUtils.Redis.RedisHelper.html#CorUtils_Redis_RedisHelper_GetConnect)

[RedisHelper.Publish(String, String)](CorUtils.Redis.RedisHelper.html#CorUtils_Redis_RedisHelper_Publish_System_String_System_String_)

[RedisHelper.GetSubscriber()](CorUtils.Redis.RedisHelper.html#CorUtils_Redis_RedisHelper_GetSubscriber)

[RedisHelper.JsonService](CorUtils.Redis.RedisHelper.html#CorUtils_Redis_RedisHelper_JsonService)

[RedisHelper.StringService](CorUtils.Redis.RedisHelper.html#CorUtils_Redis_RedisHelper_StringService)

[RedisHelper.HashService](CorUtils.Redis.RedisHelper.html#CorUtils_Redis_RedisHelper_HashService)

[RedisHelper.ListService](CorUtils.Redis.RedisHelper.html#CorUtils_Redis_RedisHelper_ListService)

[RedisHelper.SetService](CorUtils.Redis.RedisHelper.html#CorUtils_Redis_RedisHelper_SetService)

[RedisHelper.SortedSetService](CorUtils.Redis.RedisHelper.html#CorUtils_Redis_RedisHelper_SortedSetService)

[RedisHelper.CreateTransaction()](CorUtils.Redis.RedisHelper.html#CorUtils_Redis_RedisHelper_CreateTransaction)

[RedisHelper.GetDatabase()](CorUtils.Redis.RedisHelper.html#CorUtils_Redis_RedisHelper_GetDatabase)

[RedisHelper.GetServer(String)](CorUtils.Redis.RedisHelper.html#CorUtils_Redis_RedisHelper_GetServer_System_String_)

[RedisHelper.RedisTransaction(Action&lt;ITransaction&gt;)](CorUtils.Redis.RedisHelper.html#CorUtils_Redis_RedisHelper_RedisTransaction_System_Action_StackExchange_Redis_ITransaction__)

[RedisHelper.RedisLockTake(Action, TimeSpan)](CorUtils.Redis.RedisHelper.html#CorUtils_Redis_RedisHelper_RedisLockTake_System_Action_System_TimeSpan_)

[RedisHelper.SetSysCustomKey(String)](CorUtils.Redis.RedisHelper.html#CorUtils_Redis_RedisHelper_SetSysCustomKey_System_String_)

[RedisHelper.AddSysCustomKey(String)](CorUtils.Redis.RedisHelper.html#CorUtils_Redis_RedisHelper_AddSysCustomKey_System_String_)

[RedisHelper.KeyDelete(String)](CorUtils.Redis.RedisHelper.html#CorUtils_Redis_RedisHelper_KeyDelete_System_String_)

[RedisHelper.KeyDelete(String\[\])](CorUtils.Redis.RedisHelper.html#CorUtils_Redis_RedisHelper_KeyDelete_System_String___)

[RedisHelper.KeyFulsh()](CorUtils.Redis.RedisHelper.html#CorUtils_Redis_RedisHelper_KeyFulsh)

[RedisHelper.KeyExists(String)](CorUtils.Redis.RedisHelper.html#CorUtils_Redis_RedisHelper_KeyExists_System_String_)

[RedisHelper.KeyRename(String, String)](CorUtils.Redis.RedisHelper.html#CorUtils_Redis_RedisHelper_KeyRename_System_String_System_String_)

[RedisHelper.KeyExpire(String, Nullable&lt;TimeSpan&gt;)](CorUtils.Redis.RedisHelper.html#CorUtils_Redis_RedisHelper_KeyExpire_System_String_System_Nullable_System_TimeSpan__)

[RedisHelper.KeyDeleteAsync(String)](CorUtils.Redis.RedisHelper.html#CorUtils_Redis_RedisHelper_KeyDeleteAsync_System_String_)

[RedisHelper.KeyDeleteAsync(String\[\])](CorUtils.Redis.RedisHelper.html#CorUtils_Redis_RedisHelper_KeyDeleteAsync_System_String___)

[RedisHelper.KeyFulshAsync()](CorUtils.Redis.RedisHelper.html#CorUtils_Redis_RedisHelper_KeyFulshAsync)

[RedisHelper.KeyExistsAsync(String)](CorUtils.Redis.RedisHelper.html#CorUtils_Redis_RedisHelper_KeyExistsAsync_System_String_)

[RedisHelper.KeyRenameAsync(String, String)](CorUtils.Redis.RedisHelper.html#CorUtils_Redis_RedisHelper_KeyRenameAsync_System_String_System_String_)

[RedisHelper.KeyExpireAsync(String, Nullable&lt;TimeSpan&gt;)](CorUtils.Redis.RedisHelper.html#CorUtils_Redis_RedisHelper_KeyExpireAsync_System_String_System_Nullable_System_TimeSpan__)

[RedisHelper.ConvertJson&lt;T&gt;(T)](CorUtils.Redis.RedisHelper.html#CorUtils_Redis_RedisHelper_ConvertJson__1___0_)

[RedisHelper.ConvertObj&lt;T&gt;(RedisValue)](CorUtils.Redis.RedisHelper.html#CorUtils_Redis_RedisHelper_ConvertObj__1_StackExchange_Redis_RedisValue_)

[RedisHelper.ConvetList&lt;T&gt;(RedisValue\[\])](CorUtils.Redis.RedisHelper.html#CorUtils_Redis_RedisHelper_ConvetList__1_StackExchange_Redis_RedisValue___)

[RedisHelper.ConvertRedisKeys(List&lt;String&gt;)](CorUtils.Redis.RedisHelper.html#CorUtils_Redis_RedisHelper_ConvertRedisKeys_System_Collections_Generic_List_System_String__)

[RedisHelper.ConvertRedisKeys(String\[\])](CorUtils.Redis.RedisHelper.html#CorUtils_Redis_RedisHelper_ConvertRedisKeys_System_String___)

[RedisHelper.ConvertRedisKeysAddSysCustomKey(String\[\])](CorUtils.Redis.RedisHelper.html#CorUtils_Redis_RedisHelper_ConvertRedisKeysAddSysCustomKey_System_String___)

[RedisHelper.ConvertRedisValue&lt;T&gt;(T\[\])](CorUtils.Redis.RedisHelper.html#CorUtils_Redis_RedisHelper_ConvertRedisValue__1___0___)

System.Object.Equals(System.Object)

System.Object.Equals(System.Object, System.Object)

System.Object.GetHashCode()

System.Object.GetType()

System.Object.MemberwiseClone()

System.Object.ReferenceEquals(System.Object, System.Object)

System.Object.ToString()

###### **Namespace**: [CorUtils.Redis.Service](CorUtils.Redis.Service.html)

###### **Assembly**: CorUtils.dll

##### Syntax

```
public class RedisSetService : RedisHelper
```

### Constructors

#### RedisSetService(Nullable&lt;Int32&gt;)

初始化Redis的Set无序数据结构操作

##### Declaration

```
public RedisSetService(int? dbNum = null)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Nullable&lt;System.Int32&gt; | dbNum | 操作的数据库索引0-64(需要在conf文件中配置) |

### Methods

#### SetAdd&lt;T&gt;(String, T)

在Key集合中添加一个value值

##### Declaration

```
public bool SetAdd<T>(string key, T value)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key | Key名称 |
| T   | value | 值   |

##### Returns

| Type | Description |
| --- | --- |
| System.Boolean |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   | 数据类型 |

#### SetAdd&lt;T&gt;(String, List&lt;T&gt;)

在Key集合中添加多个value值

##### Declaration

```
public long SetAdd<T>(string key, List<T> value)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key | Key名称 |
| System.Collections.Generic.List&lt;T&gt; | value | 值列表 |

##### Returns

| Type | Description |
| --- | --- |
| System.Int64 |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   | 数据类型 |

#### SetAddAsync&lt;T&gt;(String, T)

在Key集合中添加一个value值

##### Declaration

```
public async Task<bool> SetAddAsync<T>(string key, T value)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key | Key名称 |
| T   | value | 值   |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Boolean&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   | 数据类型 |

#### SetAddAsync&lt;T&gt;(String, List&lt;T&gt;)

在Key集合中添加多个value值

##### Declaration

```
public async Task<long> SetAddAsync<T>(string key, List<T> value)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key | Key名称 |
| System.Collections.Generic.List&lt;T&gt; | value | 值列表 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Int64&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   | 数据类型 |

#### SetCombineDifference&lt;T&gt;(String\[\])

获取几个集合的差集

##### Declaration

```
public List<T> SetCombineDifference<T>(params string[] keys)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String\[\] | keys | 要操作的Key集合 |

##### Returns

| Type | Description |
| --- | --- |
| System.Collections.Generic.List&lt;T&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### SetCombineDifferenceAndStore(String, String\[\])

获取几个集合的差集,并保存到一个新Key中

##### Declaration

```
public long SetCombineDifferenceAndStore(string destination, params string[] keys)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | destination | 保存的新Key名称 |
| System.String\[\] | keys | 要操作的Key集合 |

##### Returns

| Type | Description |
| --- | --- |
| System.Int64 |     |

#### SetCombineDifferenceAndStoreAsync(String, String\[\])

获取几个集合的差集,并保存到一个新Key中

##### Declaration

```
public async Task<long> SetCombineDifferenceAndStoreAsync(string destination, params string[] keys)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | destination | 保存的新Key名称 |
| System.String\[\] | keys | 要操作的Key集合 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Int64&gt; |     |

#### SetCombineDifferenceAsync&lt;T&gt;(String\[\])

获取几个集合的差集

##### Declaration

```
public async Task<List<T>> SetCombineDifferenceAsync<T>(params string[] keys)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String\[\] | keys | 要操作的Key集合 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Collections.Generic.List<T&gt;> |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### SetCombineIntersect&lt;T&gt;(String\[\])

获取几个集合的交集

##### Declaration

```
public List<T> SetCombineIntersect<T>(params string[] keys)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String\[\] | keys | 要操作的Key集合 |

##### Returns

| Type | Description |
| --- | --- |
| System.Collections.Generic.List&lt;T&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### SetCombineIntersectAndStore(String, String\[\])

获取几个集合的交集,并保存到一个新Key中

##### Declaration

```
public long SetCombineIntersectAndStore(string destination, params string[] keys)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | destination | 保存的新Key名称 |
| System.String\[\] | keys | 要操作的Key集合 |

##### Returns

| Type | Description |
| --- | --- |
| System.Int64 |     |

#### SetCombineIntersectAndStoreAsync(String, String\[\])

获取几个集合的交集,并保存到一个新Key中

##### Declaration

```
public async Task<long> SetCombineIntersectAndStoreAsync(string destination, params string[] keys)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | destination | 保存的新Key名称 |
| System.String\[\] | keys | 要操作的Key集合 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Int64&gt; |     |

#### SetCombineIntersectAsync&lt;T&gt;(String\[\])

获取几个集合的交集

##### Declaration

```
public async Task<List<T>> SetCombineIntersectAsync<T>(params string[] keys)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String\[\] | keys | 要操作的Key集合 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Collections.Generic.List<T&gt;> |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### SetCombineUnion&lt;T&gt;(String\[\])

获取几个集合的并集

##### Declaration

```
public List<T> SetCombineUnion<T>(params string[] keys)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String\[\] | keys | 要操作的Key集合 |

##### Returns

| Type | Description |
| --- | --- |
| System.Collections.Generic.List&lt;T&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### SetCombineUnionAndStore(String, String\[\])

获取几个集合的并集,并保存到一个新Key中

##### Declaration

```
public long SetCombineUnionAndStore(string destination, params string[] keys)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | destination | 保存的新Key名称 |
| System.String\[\] | keys | 要操作的Key集合 |

##### Returns

| Type | Description |
| --- | --- |
| System.Int64 |     |

#### SetCombineUnionAndStoreAsync(String, String\[\])

获取几个集合的并集,并保存到一个新Key中

##### Declaration

```
public async Task<long> SetCombineUnionAndStoreAsync(string destination, params string[] keys)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | destination | 保存的新Key名称 |
| System.String\[\] | keys | 要操作的Key集合 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Int64&gt; |     |

#### SetCombineUnionAsync&lt;T&gt;(String\[\])

获取几个集合的并集

##### Declaration

```
public async Task<List<T>> SetCombineUnionAsync<T>(params string[] keys)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String\[\] | keys | 要操作的Key集合 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Collections.Generic.List<T&gt;> |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### SetContains&lt;T&gt;(String, T)

判断Key集合中是否包含指定的值

##### Declaration

```
public bool SetContains<T>(string key, T value)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| T   | value | 要判断是值 |

##### Returns

| Type | Description |
| --- | --- |
| System.Boolean |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   | 值类型 |

#### SetContainsAsync&lt;T&gt;(String, T)

判断Key集合中是否包含指定的值

##### Declaration

```
public async Task<bool> SetContainsAsync<T>(string key, T value)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| T   | value | 要判断是值 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Boolean&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   | 值类型 |

#### SetLength(String)

获取key集合值的数量

##### Declaration

```
public long SetLength(string key)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Int64 |     |

#### SetLengthAsync(String)

获取key集合值的数量

##### Declaration

```
public async Task<long> SetLengthAsync(string key)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Int64&gt; |     |

#### SetMembers&lt;T&gt;(String)

获取key所有值的集合

##### Declaration

```
public List<T> SetMembers<T>(string key)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Collections.Generic.List&lt;T&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### SetMembersAsync&lt;T&gt;(String)

获取key所有值的集合

##### Declaration

```
public async Task<List<T>> SetMembersAsync<T>(string key)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Collections.Generic.List<T&gt;> |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### SetPop&lt;T&gt;(String)

随机删除key集合中的一个值，并返回该值

##### Declaration

```
public T SetPop<T>(string key)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |

##### Returns

| Type | Description |
| --- | --- |
| T   |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### SetPopAsync&lt;T&gt;(String)

随机删除key集合中的一个值，并返回该值

##### Declaration

```
public async Task<T> SetPopAsync<T>(string key)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;T&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### SetRandomMember&lt;T&gt;(String)

随机获取key集合中的一个值

##### Declaration

```
public T SetRandomMember<T>(string key)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |

##### Returns

| Type | Description |
| --- | --- |
| T   |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   | 数据类型 |

#### SetRandomMemberAsync&lt;T&gt;(String)

随机获取key集合中的一个值

##### Declaration

```
public async Task<T> SetRandomMemberAsync<T>(string key)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;T&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   | 数据类型 |

#### SetRemove&lt;T&gt;(String, T\[\])

删除key集合中指定的value

##### Declaration

```
public long SetRemove<T>(string key, params T[] value)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| T\[\] | value |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Int64 |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### SetRemoveAsync&lt;T&gt;(String, T\[\])

删除key集合中指定的value

##### Declaration

```
public async Task<long> SetRemoveAsync<T>(string key, params T[] value)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| T\[\] | value |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Int64&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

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