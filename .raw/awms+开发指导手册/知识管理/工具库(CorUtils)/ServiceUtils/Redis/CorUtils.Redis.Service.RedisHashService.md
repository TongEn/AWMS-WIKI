# CorUtils.Redis.Service.RedisHashService

﻿

Toggle navigation

![](../logo.svg)

- 

[Show / Hide Table of Contents](#sidetoggle)

# Class RedisHashService

Hash:类似dictionary，通过索引快速定位到指定元素的，耗时均等，跟string的区别在于不用反序列化，直接修改某个字段 string的话要么是 001:序列化整个实体 要么是 001_name: 001_pwd: 多个key-value Hash的话，一个hashid-{key:value;key:value;key:value;} 可以一次性查找实体，也可以单个，还可以单个修改

##### Inheritance

System.Object

[RedisHelper](CorUtils.Redis.RedisHelper.html)

RedisHashService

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
public class RedisHashService : RedisHelper
```

### Constructors

#### RedisHashService(Nullable&lt;Int32&gt;)

初始化Redis的Hash数据结构操作

##### Declaration

```
public RedisHashService(int? dbNum = null)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Nullable&lt;System.Int32&gt; | dbNum | 操作的数据库索引0-64(需要在conf文件中配置) |

### Methods

#### HashDecrement(String, String, Double)

数字减少val，返回自减少的值

##### Declaration

```
public double HashDecrement(string key, string dataKey, double val = 1)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| System.String | dataKey |     |
| System.Double | val | 可以为负 |

##### Returns

| Type | Description |
| --- | --- |
| System.Double | 减少后的值 |

#### HashDecrementAsync(String, String, Double)

异步方法 数字减少val，返回自减少的值

##### Declaration

```
public async Task<double> HashDecrementAsync(string key, string dataKey, double val = 1)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| System.String | dataKey |     |
| System.Double | val | 可以为负 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Double&gt; | 减少后的值 |

#### HashDelete(String, String)

移除hash中的某值

##### Declaration

```
public bool HashDelete(string key, string dataKey)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| System.String | dataKey |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Boolean |     |

#### HashDelete(String, String\[\])

移除hash中的多个值

##### Declaration

```
public long HashDelete(string key, params string[] dataKeys)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| System.String\[\] | dataKeys |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Int64 |     |

#### HashDeleteAsync(String, String)

异步方法 移除hash中的某值

##### Declaration

```
public async Task<bool> HashDeleteAsync(string key, string dataKey)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| System.String | dataKey |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Boolean&gt; |     |

#### HashDeleteAsync(String, String\[\])

异步方法 移除hash中的多个值

##### Declaration

```
public async Task<long> HashDeleteAsync(string key, params string[] dataKeys)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| System.String\[\] | dataKeys |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Int64&gt; |     |

#### HashExists(String, String)

判断某个数据是否已经被缓存

##### Declaration

```
public bool HashExists(string key, string dataKey)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| System.String | dataKey |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Boolean |     |

#### HashExistsAsync(String, String)

异步方法 判断某个数据是否已经被缓存

##### Declaration

```
public async Task<bool> HashExistsAsync(string key, string dataKey)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| System.String | dataKey |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Boolean&gt; |     |

#### HashGet&lt;T&gt;(String, String)

从hash表获取数据

##### Declaration

```
public T HashGet<T>(string key, string dataKey)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| System.String | dataKey |     |

##### Returns

| Type | Description |
| --- | --- |
| T   |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### HashGetAll&lt;T&gt;(String)

获取hashkey所有key与值，必须保证Key内的所有数据类型一致

##### Declaration

```
public Dictionary<string, T> HashGetAll<T>(string key)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Collections.Generic.Dictionary&lt;System.String, T&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### HashGetAllAsync&lt;T&gt;(String)

获取hashkey所有key与值，必须保证Key内的所有数据类型一致

##### Declaration

```
public async Task<Dictionary<string, T>> HashGetAllAsync<T>(string key)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Collections.Generic.Dictionary<System.String, T&gt;> |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### HashGetAsync&lt;T&gt;(String, String)

异步方法 从hash表获取数据

##### Declaration

```
public async Task<T> HashGetAsync<T>(string key, string dataKey)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| System.String | dataKey |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;T&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### HashIncrement(String, String, Double)

数字增长val，返回自增后的值

##### Declaration

```
public double HashIncrement(string key, string dataKey, double val = 1)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| System.String | dataKey |     |
| System.Double | val | 可以为负 |

##### Returns

| Type | Description |
| --- | --- |
| System.Double | 增长后的值 |

#### HashIncrementAsync(String, String, Double)

异步方法 数字增长val，返回自增后的值

##### Declaration

```
public async Task<double> HashIncrementAsync(string key, string dataKey, double val = 1)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| System.String | dataKey |     |
| System.Double | val | 可以为负 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Double&gt; | 增长后的值 |

#### HashKeys(String)

获取hashkey所有key名称

##### Declaration

```
public string[] HashKeys(string key)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |

##### Returns

| Type | Description |
| --- | --- |
| System.String\[\] |     |

#### HashKeysAsync(String)

异步方法 获取hashkey所有key名称

##### Declaration

```
public async Task<string[]> HashKeysAsync(string key)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.String\[\]&gt; |     |

#### HashSet&lt;T&gt;(String, String, T)

存储数据到hash表

##### Declaration

```
public bool HashSet<T>(string key, string dataKey, T t)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| System.String | dataKey |     |
| T   | t   |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Boolean |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### HashSetAsync&lt;T&gt;(String, String, T)

异步方法 存储数据到hash表

##### Declaration

```
public async Task<bool> HashSetAsync<T>(string key, string dataKey, T t)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| System.String | dataKey |     |
| T   | t   |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Boolean&gt; |     |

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