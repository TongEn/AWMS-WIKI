# CorUtils.Redis.Service.RedisStringService

﻿

Toggle navigation

![](../logo.svg)

- 

[Show / Hide Table of Contents](#sidetoggle)

# Class RedisStringService

key-value 键值对:value可以是序列化的数据

##### Inheritance

System.Object

[RedisHelper](CorUtils.Redis.RedisHelper.html)

RedisStringService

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
public class RedisStringService : RedisHelper
```

### Constructors

#### RedisStringService(Nullable&lt;Int32&gt;)

初始化Redis的String数据结构操作

##### Declaration

```
public RedisStringService(int? dbNum = null)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Nullable&lt;System.Int32&gt; | dbNum | 操作的数据库索引0-64(需要在conf文件中配置) |

### Methods

#### StringAppend(String, String)

在原有key的value值之后追加value

##### Declaration

```
public long StringAppend(string key, string value)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key | 追加的Key名称 |
| System.String | value | 追加的值 |

##### Returns

| Type | Description |
| --- | --- |
| System.Int64 |     |

#### StringAppendAsync(String, String)

异步方法 在原有key的value值之后追加value

##### Declaration

```
public async Task<long> StringAppendAsync(string key, string value)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key | 追加的Key名称 |
| System.String | value | 追加的值 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Int64&gt; |     |

#### StringDecrement(String, Double)

数字减少val，返回自减少的值

##### Declaration

```
public double StringDecrement(string key, double val = 1)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| System.Double | val | 可以为负 |

##### Returns

| Type | Description |
| --- | --- |
| System.Double | 减少后的值 |

#### StringDecrementAsync(String, Double)

异步方法 数字减少val，返回自减少的值

##### Declaration

```
public async Task<double> StringDecrementAsync(string key, double val = 1)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| System.Double | val | 可以为负 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Double&gt; | 减少后的值 |

#### StringGet(String)

获取单个key的值

##### Declaration

```
public string StringGet(string key)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key | 要读取的Key名称 |

##### Returns

| Type | Description |
| --- | --- |
| System.String |     |

#### StringGet(String\[\])

获取多个key的value值

##### Declaration

```
public List<string> StringGet(params string[] keys)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String\[\] | keys | 要获取值的Key集合 |

##### Returns

| Type | Description |
| --- | --- |
| System.Collections.Generic.List&lt;System.String&gt; |     |

#### StringGet&lt;T&gt;(String)

获取单个key的value值

##### Declaration

```
public T StringGet<T>(string key)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key | 要获取值的Key集合 |

##### Returns

| Type | Description |
| --- | --- |
| T   |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   | 返回数据类型 |

#### StringGet&lt;T&gt;(String\[\])

获取多个key的value值

##### Declaration

```
public List<T> StringGet<T>(params string[] keys)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String\[\] | keys | 要获取值的Key集合 |

##### Returns

| Type | Description |
| --- | --- |
| System.Collections.Generic.List&lt;T&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   | 返回数据类型 |

#### StringGetAsync(String)

异步方法 获取单个key的值

##### Declaration

```
public async Task<string> StringGetAsync(string key)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key | 要读取的Key名称 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.String&gt; |     |

#### StringGetAsync(String\[\])

异步方法 获取多个key的value值

##### Declaration

```
public async Task<List<string>> StringGetAsync(params string[] keys)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String\[\] | keys | 要获取值的Key集合 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Collections.Generic.List<System.String&gt;> |     |

#### StringGetAsync&lt;T&gt;(String)

异步方法 获取单个key的value值

##### Declaration

```
public async Task<T> StringGetAsync<T>(string key)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key | 要获取值的Key集合 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;T&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   | 返回数据类型 |

#### StringGetAsync&lt;T&gt;(String\[\])

异步方法 获取多个key的value值

##### Declaration

```
public async Task<List<T>> StringGetAsync<T>(params string[] keys)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String\[\] | keys | 要获取值的Key集合 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Collections.Generic.List<T&gt;> |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   | 返回数据类型 |

#### StringGetByBatch(List&lt;String&gt;)

##### Declaration

```
public List<string> StringGetByBatch(List<string> keys)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.List&lt;System.String&gt; | keys |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Collections.Generic.List&lt;System.String&gt; |     |

#### StringGetLength(String)

获取值的长度

##### Declaration

```
public long StringGetLength(string key)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key | Key名称 |

##### Returns

| Type | Description |
| --- | --- |
| System.Int64 |     |

#### StringGetLengthAsync(String)

异步方法 获取值的长度

##### Declaration

```
public async Task<long> StringGetLengthAsync(string key)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key | Key名称 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Int64&gt; |     |

#### StringGetSet(String, String)

获取旧值赋上新值

##### Declaration

```
public string StringGetSet(string key, string value)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key | Key名称 |
| System.String | value | 新值  |

##### Returns

| Type | Description |
| --- | --- |
| System.String |     |

#### StringGetSet&lt;T&gt;(String, T)

获取旧值赋上新值

##### Declaration

```
public T StringGetSet<T>(string key, T value)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key | Key名称 |
| T   | value | 新值  |

##### Returns

| Type | Description |
| --- | --- |
| T   |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   | 数据类型 |

#### StringGetSetAsync(String, String)

异步方法 获取旧值赋上新值

##### Declaration

```
public async Task<string> StringGetSetAsync(string key, string value)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key | Key名称 |
| System.String | value | 新值  |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.String&gt; |     |

#### StringGetSetAsync&lt;T&gt;(String, T)

异步方法 获取旧值赋上新值

##### Declaration

```
public async Task<T> StringGetSetAsync<T>(string key, T value)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key | Key名称 |
| T   | value | 新值  |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;T&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   | 数据类型 |

#### StringIncrement(String, Double)

数字增长val，返回自增后的值

##### Declaration

```
public double StringIncrement(string key, double val = 1)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| System.Double | val | 可以为负 |

##### Returns

| Type | Description |
| --- | --- |
| System.Double | 增长后的值 |

#### StringIncrementAsync(String, Double)

异步方法 数字增长val，返回自增后的值

##### Declaration

```
public async Task<double> StringIncrementAsync(string key, double val = 1)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| System.Double | val | 可以为负 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Double&gt; | 增长后的值 |

#### StringSet(Dictionary&lt;String, String&gt;)

添加多个key/value

##### Declaration

```
public bool StringSet(Dictionary<string, string> valueList)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.Dictionary&lt;System.String, System.String&gt; | valueList | key/value集合 |

##### Returns

| Type | Description |
| --- | --- |
| System.Boolean |     |

#### StringSet(String, String, Nullable&lt;TimeSpan&gt;)

添加单个key value

##### Declaration

```
public bool StringSet(string key, string value, TimeSpan? expiry = null)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key | Redis Key |
| System.String | value | 保存的值 |
| System.Nullable&lt;System.TimeSpan&gt; | expiry | 过期时间 |

##### Returns

| Type | Description |
| --- | --- |
| System.Boolean |     |

#### StringSet&lt;T&gt;(String, T, Nullable&lt;TimeSpan&gt;)

保存一个对象

##### Declaration

```
public bool StringSet<T>(string key, T value, TimeSpan? expiry = null)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key | 保存的Key名称 |
| T   | value | 对象实体 |
| System.Nullable&lt;System.TimeSpan&gt; | expiry | 过期时间 |

##### Returns

| Type | Description |
| --- | --- |
| System.Boolean |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   | 对象类型 |

#### StringSetAsync(Dictionary&lt;String, String&gt;)

异步方法 添加多个key/value

##### Declaration

```
public async Task<bool> StringSetAsync(Dictionary<string, string> valueList)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.Dictionary&lt;System.String, System.String&gt; | valueList | key/value集合 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Boolean&gt; |     |

#### StringSetAsync(String, String, Nullable&lt;TimeSpan&gt;)

异步方法 保存单个key value

##### Declaration

```
public async Task<bool> StringSetAsync(string key, string value, TimeSpan? expiry = null)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key | Redis Key |
| System.String | value | 保存的值 |
| System.Nullable&lt;System.TimeSpan&gt; | expiry | 过期时间 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Boolean&gt; |     |

#### StringSetAsync&lt;T&gt;(String, T, Nullable&lt;TimeSpan&gt;)

异步方法 保存一个对象

##### Declaration

```
public async Task<bool> StringSetAsync<T>(string key, T obj, TimeSpan? expiry = null)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key | 保存的Key名称 |
| T   | obj | 对象实体 |
| System.Nullable&lt;System.TimeSpan&gt; | expiry | 过期时间 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Boolean&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   | 对象类型 |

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