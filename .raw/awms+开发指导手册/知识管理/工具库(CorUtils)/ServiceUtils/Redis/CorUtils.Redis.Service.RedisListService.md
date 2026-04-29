# CorUtils.Redis.Service.RedisListService

﻿

Toggle navigation

![](../logo.svg)

- 

[Show / Hide Table of Contents](#sidetoggle)

# Class RedisListService

Redis list的实现为一个双向链表，即可以支持反向查找和遍历，更方便操作，不过带来了部分额外的内存开销， Redis内部的很多实现，包括发送缓冲队列等也都是用的这个数据结构。  
一般是左进右出或者右进左出

##### Inheritance

System.Object

[RedisHelper](CorUtils.Redis.RedisHelper.html)

RedisListService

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
public class RedisListService : RedisHelper
```

### Constructors

#### RedisListService(Nullable&lt;Int32&gt;)

初始化Redis的List数据结构操作

##### Declaration

```
public RedisListService(int? dbNum = null)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Nullable&lt;System.Int32&gt; | dbNum | 操作的数据库索引0-64(需要在conf文件中配置) |

### Methods

#### ListGetByIndex&lt;T&gt;(String, Int64)

从key的List获取指定索引的值

##### Declaration

```
public T ListGetByIndex<T>(string key, long index)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| System.Int64 | index |     |

##### Returns

| Type | Description |
| --- | --- |
| T   |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### ListGetByIndexAsync&lt;T&gt;(String, Int64)

从key的List获取指定索引的值

##### Declaration

```
public async Task<T> ListGetByIndexAsync<T>(string key, long index)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| System.Int64 | index |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;T&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### ListInsertAfter&lt;T&gt;(String, T, T)

在key的List指定值pivot之后插入value，返回集合总数

##### Declaration

```
public long ListInsertAfter<T>(string key, T pivot, T value)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| T   | pivot | 索引值 |
| T   | value | 要插入的值 |

##### Returns

| Type | Description |
| --- | --- |
| System.Int64 |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### ListInsertAfterAsync&lt;T&gt;(String, T, T)

在key的List指定值pivot之后插入value，返回集合总数

##### Declaration

```
public async Task<long> ListInsertAfterAsync<T>(string key, T pivot, T value)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| T   | pivot | 索引值 |
| T   | value | 要插入的值 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Int64&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### ListInsertBefore&lt;T&gt;(String, T, T)

在key的List指定值pivot之前插入value，返回集合总数

##### Declaration

```
public long ListInsertBefore<T>(string key, T pivot, T value)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| T   | pivot | 索引值 |
| T   | value | 要插入的值 |

##### Returns

| Type | Description |
| --- | --- |
| System.Int64 |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### ListInsertBeforeAsync&lt;T&gt;(String, T, T)

在key的List指定值pivot之前插入value，返回集合总数

##### Declaration

```
public async Task<long> ListInsertBeforeAsync<T>(string key, T pivot, T value)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| T   | pivot | 索引值 |
| T   | value | 要插入的值 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Int64&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### ListLeftPop&lt;T&gt;(String)

从左侧向list中取出一个值并从list中删除

##### Declaration

```
public T ListLeftPop<T>(string key)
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

#### ListLeftPopAsync&lt;T&gt;(String)

从左侧向list中取出一个值并从list中删除

##### Declaration

```
public async Task<T> ListLeftPopAsync<T>(string key)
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

#### ListLeftPush&lt;T&gt;(String, T)

从左侧向list中添加一个值，返回集合总数

##### Declaration

```
public long ListLeftPush<T>(string key, T value)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| T   | value |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Int64 |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### ListLeftPush&lt;T&gt;(String, List&lt;T&gt;)

从左侧向list中添加多个值，返回集合总数

##### Declaration

```
public long ListLeftPush<T>(string key, List<T> value)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| System.Collections.Generic.List&lt;T&gt; | value |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Int64 |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### ListLeftPushAsync&lt;T&gt;(String, T)

从左侧向list中添加一个值，返回集合总数

##### Declaration

```
public async Task<long> ListLeftPushAsync<T>(string key, T value)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| T   | value |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Int64&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### ListLeftPushAsync&lt;T&gt;(String, List&lt;T&gt;)

从左侧向list中添加多个值，返回集合总数

##### Declaration

```
public async Task<long> ListLeftPushAsync<T>(string key, List<T> value)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| System.Collections.Generic.List&lt;T&gt; | value |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Int64&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### ListLength(String)

获取key的list中数据个数

##### Declaration

```
public long ListLength(string key)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Int64 |     |

#### ListLengthAsync(String)

获取key的list中数据个数

##### Declaration

```
public async Task<long> ListLengthAsync(string key)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Int64&gt; |     |

#### ListRange&lt;T&gt;(String)

从key的list中取出所有数据

##### Declaration

```
public List<T> ListRange<T>(string key)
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

#### ListRangeAsync&lt;T&gt;(String)

从key的list中取出所有数据

##### Declaration

```
public async Task<List<T>> ListRangeAsync<T>(string key)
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

#### ListRemove&lt;T&gt;(String, T)

从key的List中移除指定的值，返回删除个数

##### Declaration

```
public long ListRemove<T>(string key, T value)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| T   | value |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Int64 |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### ListRemoveAsync&lt;T&gt;(String, T)

从key的List中移除指定的值，返回删除个数

##### Declaration

```
public async Task<long> ListRemoveAsync<T>(string key, T value)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| T   | value |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Int64&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### ListRightPop&lt;T&gt;(String)

从右侧向list中取出一个值并从list中删除

##### Declaration

```
public T ListRightPop<T>(string key)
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

#### ListRightPopAsync&lt;T&gt;(String)

从右侧向list中取出一个值并从list中删除

##### Declaration

```
public async Task<T> ListRightPopAsync<T>(string key)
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

#### ListRightPopLeftPush&lt;T&gt;(String, String)

从key的List中右侧取出一个值，并从左侧添加到destination集合中，且返回该数据对象

##### Declaration

```
public T ListRightPopLeftPush<T>(string key, string destination)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key | 要取出数据的List名称 |
| System.String | destination | 要添加到的List名称 |

##### Returns

| Type | Description |
| --- | --- |
| T   |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### ListRightPopLeftPushAsync&lt;T&gt;(String, String)

从key的List中右侧取出一个值，并从左侧添加到destination集合中，且返回该数据对象

##### Declaration

```
public async Task<T> ListRightPopLeftPushAsync<T>(string key, string destination)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key | 要取出数据的List名称 |
| System.String | destination | 要添加到的List名称 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;T&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### ListRightPush&lt;T&gt;(String, T)

从右侧向list中添加一个值，返回集合总数

##### Declaration

```
public long ListRightPush<T>(string key, T value)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| T   | value |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Int64 |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### ListRightPush&lt;T&gt;(String, List&lt;T&gt;)

从右侧向list中添加多个值，返回集合总数

##### Declaration

```
public long ListRightPush<T>(string key, List<T> value)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| System.Collections.Generic.List&lt;T&gt; | value |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Int64 |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### ListRightPushAsync&lt;T&gt;(String, T)

从右侧向list中添加一个值，返回集合总数

##### Declaration

```
public async Task<long> ListRightPushAsync<T>(string key, T value)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| T   | value |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Int64&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### ListRightPushAsync&lt;T&gt;(String, List&lt;T&gt;)

从右侧向list中添加多个值，返回集合总数

##### Declaration

```
public async Task<long> ListRightPushAsync<T>(string key, List<T> value)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| System.Collections.Generic.List&lt;T&gt; | value |     |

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