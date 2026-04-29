# CorUtils.Redis.RedisHelper

﻿

Toggle navigation

![](../logo.svg)

- 

[Show / Hide Table of Contents](#sidetoggle)

# Class RedisHelper

Redis操作方法基础类

##### Inheritance

System.Object

RedisHelper

[RedisHashService](CorUtils.Redis.Service.RedisHashService.html)

[RedisJsonService](CorUtils.Redis.Service.RedisJsonService.html)

[RedisListService](CorUtils.Redis.Service.RedisListService.html)

[RedisSetService](CorUtils.Redis.Service.RedisSetService.html)

[RedisSortedSetService](CorUtils.Redis.Service.RedisSortedSetService.html)

[RedisStringService](CorUtils.Redis.Service.RedisStringService.html)

##### Inherited Members

System.Object.Equals(System.Object)

System.Object.Equals(System.Object, System.Object)

System.Object.GetHashCode()

System.Object.GetType()

System.Object.MemberwiseClone()

System.Object.ReferenceEquals(System.Object, System.Object)

System.Object.ToString()

###### **Namespace**: [CorUtils.Redis](CorUtils.Redis.html)

###### **Assembly**: CorUtils.dll

##### Syntax

```
public abstract class RedisHelper
```

### Constructors

#### RedisHelper(Nullable&lt;Int32&gt;)

初始化Redis操作方法基础类

##### Declaration

```
protected RedisHelper(int? dbNum = null)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Nullable&lt;System.Int32&gt; | dbNum | 操作的数据库索引0-64(需要在conf文件中配置) |

### Fields

#### \_conn

网站Redis 链接字符串

##### Declaration

```
protected readonly ConnectionMultiplexer _conn
```

##### Field Value

| Type | Description |
| --- | --- |
| StackExchange.Redis.ConnectionMultiplexer |     |

#### CustomKey

网站Redis 系统自定义Key前缀

##### Declaration

```
protected string CustomKey
```

##### Field Value

| Type | Description |
| --- | --- |
| System.String |     |

#### redis

Redis操作对象

##### Declaration

```
protected readonly IDatabase redis
```

##### Field Value

| Type | Description |
| --- | --- |
| StackExchange.Redis.IDatabase |     |

### Properties

#### HashService

获取Redis的Hash数据类型操作辅助方法类

##### Declaration

```
public static RedisHashService HashService { get; }
```

##### Property Value

| Type | Description |
| --- | --- |
| [RedisHashService](CorUtils.Redis.Service.RedisHashService.html) |     |

#### JsonService

获取Redis的Json数据类型操作辅助方法类

##### Declaration

```
public static RedisJsonService JsonService { get; }
```

##### Property Value

| Type | Description |
| --- | --- |
| [RedisJsonService](CorUtils.Redis.Service.RedisJsonService.html) |     |

#### ListService

获取Redis的List数据类型操作辅助方法类

##### Declaration

```
public static RedisListService ListService { get; }
```

##### Property Value

| Type | Description |
| --- | --- |
| [RedisListService](CorUtils.Redis.Service.RedisListService.html) |     |

#### SetService

获取Redis的Set无序集合数据类型操作辅助方法类

##### Declaration

```
public static RedisSetService SetService { get; }
```

##### Property Value

| Type | Description |
| --- | --- |
| [RedisSetService](CorUtils.Redis.Service.RedisSetService.html) |     |

#### SortedSetService

获取Redis的SortedSet(ZSet)有序集合数据类型操作辅助方法类

##### Declaration

```
public static RedisSortedSetService SortedSetService { get; }
```

##### Property Value

| Type | Description |
| --- | --- |
| [RedisSortedSetService](CorUtils.Redis.Service.RedisSortedSetService.html) |     |

#### StringService

获取Redis的String数据类型操作辅助方法类

##### Declaration

```
public static RedisStringService StringService { get; }
```

##### Property Value

| Type | Description |
| --- | --- |
| [RedisStringService](CorUtils.Redis.Service.RedisStringService.html) |     |

### Methods

#### AddSysCustomKey(String)

组合缓存Key名称

##### Declaration

```
public string AddSysCustomKey(string oldKey)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | oldKey |     |

##### Returns

| Type | Description |
| --- | --- |
| System.String |     |

#### ConvertJson&lt;T&gt;(T)

将对象转换成string字符串

##### Declaration

```
protected string ConvertJson<T>(T value)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| T   | value |     |

##### Returns

| Type | Description |
| --- | --- |
| System.String |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### ConvertObj&lt;T&gt;(RedisValue)

将值反系列化成对象

##### Declaration

```
protected T ConvertObj<T>(RedisValue value)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| StackExchange.Redis.RedisValue | value |     |

##### Returns

| Type | Description |
| --- | --- |
| T   |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### ConvertRedisKeys(List&lt;String&gt;)

将string类型的Key转换成 StackExchange.Redis.RedisKey 型的Key

##### Declaration

```
protected RedisKey[] ConvertRedisKeys(List<string> redisKeys)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.List&lt;System.String&gt; | redisKeys |     |

##### Returns

| Type | Description |
| --- | --- |
| StackExchange.Redis.RedisKey\[\] |     |

#### ConvertRedisKeys(String\[\])

将string类型的Key转换成 StackExchange.Redis.RedisKey 型的Key

##### Declaration

```
protected RedisKey[] ConvertRedisKeys(params string[] redisKeys)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String\[\] | redisKeys |     |

##### Returns

| Type | Description |
| --- | --- |
| StackExchange.Redis.RedisKey\[\] |     |

#### ConvertRedisKeysAddSysCustomKey(String\[\])

将string类型的Key转换成 StackExchange.Redis.RedisKey 型的Key，并添加前缀字符串

##### Declaration

```
protected RedisKey[] ConvertRedisKeysAddSysCustomKey(params string[] redisKeys)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String\[\] | redisKeys |     |

##### Returns

| Type | Description |
| --- | --- |
| StackExchange.Redis.RedisKey\[\] |     |

#### ConvertRedisValue&lt;T&gt;(T\[\])

将值集合转换成RedisValue集合

##### Declaration

```
protected RedisValue[] ConvertRedisValue<T>(params T[] redisValues)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| T\[\] | redisValues |     |

##### Returns

| Type | Description |
| --- | --- |
| StackExchange.Redis.RedisValue\[\] |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### ConvetList&lt;T&gt;(RedisValue\[\])

将值反系列化成对象集合

##### Declaration

```
protected List<T> ConvetList<T>(RedisValue[] values)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| StackExchange.Redis.RedisValue\[\] | values |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Collections.Generic.List&lt;T&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### CreateTransaction()

获取Redis事务对象

##### Declaration

```
public ITransaction CreateTransaction()
```

##### Returns

| Type | Description |
| --- | --- |
| StackExchange.Redis.ITransaction |     |

#### GetConnect()

获取连接

##### Declaration

```
public static ConnectionMultiplexer GetConnect()
```

##### Returns

| Type | Description |
| --- | --- |
| StackExchange.Redis.ConnectionMultiplexer |     |

#### GetDatabase()

获取Redis服务和常用操作对象

##### Declaration

```
public IDatabase GetDatabase()
```

##### Returns

| Type | Description |
| --- | --- |
| StackExchange.Redis.IDatabase |     |

#### GetServer(String)

获取Redis服务

##### Declaration

```
public IServer GetServer(string hostAndPort)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | hostAndPort |     |

##### Returns

| Type | Description |
| --- | --- |
| StackExchange.Redis.IServer |     |

#### GetSubscriber()

GetSubscriber

##### Declaration

```
public ISubscriber GetSubscriber()
```

##### Returns

| Type | Description |
| --- | --- |
| StackExchange.Redis.ISubscriber | Subscriber |

#### KeyDelete(String)

删除单个key

##### Declaration

```
public bool KeyDelete(string key)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key | 要删除的key |

##### Returns

| Type | Description |
| --- | --- |
| System.Boolean | 是否删除成功 |

#### KeyDelete(String\[\])

删除多个key

##### Declaration

```
public long KeyDelete(params string[] keys)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String\[\] | keys | 要删除的key集合 |

##### Returns

| Type | Description |
| --- | --- |
| System.Int64 | 成功删除的个数 |

#### KeyDeleteAsync(String)

删除单个key

##### Declaration

```
public async Task<bool> KeyDeleteAsync(string key)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key | 要删除的key |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Boolean&gt; | 是否删除成功 |

#### KeyDeleteAsync(String\[\])

删除多个key

##### Declaration

```
public async Task<long> KeyDeleteAsync(params string[] keys)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String\[\] | keys | 要删除的key集合 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Int64&gt; | 成功删除的个数 |

#### KeyExists(String)

判断key是否存在

##### Declaration

```
public bool KeyExists(string key)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key | 要判断的key |

##### Returns

| Type | Description |
| --- | --- |
| System.Boolean |     |

#### KeyExistsAsync(String)

判断key是否存在

##### Declaration

```
public async Task<bool> KeyExistsAsync(string key)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key | 要判断的key |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Boolean&gt; |     |

#### KeyExpire(String, Nullable&lt;TimeSpan&gt;)

设置Key的过期时间

##### Declaration

```
public bool KeyExpire(string key, TimeSpan? expiry = null)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key | redis key |
| System.Nullable&lt;System.TimeSpan&gt; | expiry | 过期时间 |

##### Returns

| Type | Description |
| --- | --- |
| System.Boolean |     |

#### KeyExpireAsync(String, Nullable&lt;TimeSpan&gt;)

设置Key的过期时间

##### Declaration

```
public async Task<bool> KeyExpireAsync(string key, TimeSpan? expiry = null)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key | redis key |
| System.Nullable&lt;System.TimeSpan&gt; | expiry | 过期时间 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Boolean&gt; |     |

#### KeyFulsh()

清空当前DataBase中所有Key

##### Declaration

```
public void KeyFulsh()
```

#### KeyFulshAsync()

清空当前DataBase中所有Key

##### Declaration

```
public async Task KeyFulshAsync()
```

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task |     |

#### KeyRename(String, String)

重新命名key

##### Declaration

```
public bool KeyRename(string key, string newKey)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key | 就的redis key |
| System.String | newKey | 新的redis key |

##### Returns

| Type | Description |
| --- | --- |
| System.Boolean |     |

#### KeyRenameAsync(String, String)

重新命名key

##### Declaration

```
public async Task<bool> KeyRenameAsync(string key, string newKey)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key | 就的redis key |
| System.String | newKey | 新的redis key |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Boolean&gt; |     |

#### Publish(String, String)

Redis Pub

##### Declaration

```
public long Publish(string topic, string msg)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | topic | channel |
| System.String | msg | 消息  |

##### Returns

| Type | Description |
| --- | --- |
| System.Int64 | 收到消息的Client数 |

#### RedisLockTake(Action, TimeSpan)

Redis锁

##### Declaration

```
public void RedisLockTake(Action act, TimeSpan ts)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Action | act |     |
| System.TimeSpan | ts  | 锁住时间 |

#### RedisTransaction(Action&lt;ITransaction&gt;)

执行Redis事务

##### Declaration

```
public bool RedisTransaction(Action<ITransaction> act)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Action&lt;StackExchange.Redis.ITransaction&gt; | act |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Boolean |     |

#### SetSysCustomKey(String)

设置前缀

##### Declaration

```
public void SetSysCustomKey(string customKey)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | customKey |     |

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