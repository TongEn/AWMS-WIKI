# CorUtils.Redis.Service.RedisSortedSetService

﻿

Toggle navigation

![](../logo.svg)

- 

[Show / Hide Table of Contents](#sidetoggle)

# Class RedisSortedSetService

Sorted Sets是将 Set 中的元素增加了一个权重参数 score，使得集合中的元素能够按 score 进行有序排列 1.带有权重的元素，比如一个游戏的用户得分排行榜 2.比较复杂的数据结构，一般用到的场景不算太多

##### Inheritance

System.Object

[RedisHelper](CorUtils.Redis.RedisHelper.html)

RedisSortedSetService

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
public class RedisSortedSetService : RedisHelper
```

### Constructors

#### RedisSortedSetService(Nullable&lt;Int32&gt;)

初始化Redis的SortedSet有序数据结构操作

##### Declaration

```
public RedisSortedSetService(int? dbNum = null)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Nullable&lt;System.Int32&gt; | dbNum | 操作的数据库索引0-64(需要在conf文件中配置) |

### Methods

#### SortedSetAdd&lt;T&gt;(String, T, Nullable&lt;Double&gt;)

添加一个值到Key

##### Declaration

```
public bool SortedSetAdd<T>(string key, T value, double? score = null)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| T   | value |     |
| System.Nullable&lt;System.Double&gt; | score | 排序分数，为空将获取集合中最大score加1 |

##### Returns

| Type | Description |
| --- | --- |
| System.Boolean |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### SortedSetAdd&lt;T&gt;(String, List&lt;T&gt;, Nullable&lt;Double&gt;)

添加一个集合到Key

##### Declaration

```
public long SortedSetAdd<T>(string key, List<T> value, double? score = null)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| System.Collections.Generic.List&lt;T&gt; | value |     |
| System.Nullable&lt;System.Double&gt; | score | 排序分数，为空将获取集合中最大score加1 |

##### Returns

| Type | Description |
| --- | --- |
| System.Int64 |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### SortedSetAddAsync&lt;T&gt;(String, T, Nullable&lt;Double&gt;)

添加一个值到Key

##### Declaration

```
public async Task<bool> SortedSetAddAsync<T>(string key, T value, double? score = null)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| T   | value |     |
| System.Nullable&lt;System.Double&gt; | score | 排序分数，为空将获取集合中最大score加1 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Boolean&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### SortedSetAddAsync&lt;T&gt;(String, List&lt;T&gt;, Nullable&lt;Double&gt;)

添加一个集合到Key

##### Declaration

```
public async Task<long> SortedSetAddAsync<T>(string key, List<T> value, double? score = null)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| System.Collections.Generic.List&lt;T&gt; | value |     |
| System.Nullable&lt;System.Double&gt; | score | 排序分数，为空将获取集合中最大score加1 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Int64&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### SortedSetCombineIntersectAndStore(String, String\[\])

获取几个集合的交集,并保存到一个新Key中

##### Declaration

```
public long SortedSetCombineIntersectAndStore(string destination, params string[] keys)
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

#### SortedSetCombineIntersectAndStoreAsync(String, String\[\])

获取几个集合的交集,并保存到一个新Key中

##### Declaration

```
public async Task<long> SortedSetCombineIntersectAndStoreAsync(string destination, params string[] keys)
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

#### SortedSetCombineUnionAndStore(String, String\[\])

获取几个集合的并集,并保存到一个新Key中

##### Declaration

```
public long SortedSetCombineUnionAndStore(string destination, params string[] keys)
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

#### SortedSetCombineUnionAndStoreAsync(String, String\[\])

获取几个集合的并集,并保存到一个新Key中

##### Declaration

```
public async Task<long> SortedSetCombineUnionAndStoreAsync(string destination, params string[] keys)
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

#### SortedSetDecrement&lt;T&gt;(String, T, Double)

修改指定Key和值的Scores在原值上减去scores，并返回最终Scores

##### Declaration

```
public double SortedSetDecrement<T>(string key, T value, double scores)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| T   | value |     |
| System.Double | scores |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Double |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### SortedSetDecrementAsync&lt;T&gt;(String, T, Double)

修改指定Key和值的Scores在原值上减去scores，并返回最终Scores

##### Declaration

```
public async Task<double> SortedSetDecrementAsync<T>(string key, T value, double scores)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| T   | value |     |
| System.Double | scores |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Double&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### SortedSetIncrement&lt;T&gt;(String, T, Double)

修改指定Key和值的Scores在原值上增加scores，并返回最终Scores

##### Declaration

```
public double SortedSetIncrement<T>(string key, T value, double scores)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| T   | value |     |
| System.Double | scores |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Double |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### SortedSetIncrementAsync&lt;T&gt;(String, T, Double)

修改指定Key和值的Scores在原值上增加scores，并返回最终Scores

##### Declaration

```
public async Task<double> SortedSetIncrementAsync<T>(string key, T value, double scores)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| T   | value |     |
| System.Double | scores |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Double&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### SortedSetLength(String)

获取集合中的数量

##### Declaration

```
public long SortedSetLength(string key)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Int64 |     |

#### SortedSetLengthAsync(String)

获取集合中的数量

##### Declaration

```
public async Task<long> SortedSetLengthAsync(string key)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Int64&gt; |     |

#### SortedSetLengthByValue&lt;T&gt;(String, T, T)

获取指定起始值到结束值的集合数量

##### Declaration

```
public long SortedSetLengthByValue<T>(string key, T startValue, T endValue)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| T   | startValue | 起始值 |
| T   | endValue | 结束值 |

##### Returns

| Type | Description |
| --- | --- |
| System.Int64 |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### SortedSetLengthByValueAsync&lt;T&gt;(String, T, T)

获取指定起始值到结束值的集合数量

##### Declaration

```
public async Task<long> SortedSetLengthByValueAsync<T>(string key, T startValue, T endValue)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| T   | startValue | 起始值 |
| T   | endValue | 结束值 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Int64&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### SortedSetMaxScore(String)

获取指定Key中最大Score值

##### Declaration

```
public double SortedSetMaxScore(string key)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Double |     |

#### SortedSetMaxScoreAsync(String)

获取指定Key中最大Score值

##### Declaration

```
public async Task<double> SortedSetMaxScoreAsync(string key)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Double&gt; |     |

#### SortedSetMinScore(String)

获取指定Key中最小Score值

##### Declaration

```
public double SortedSetMinScore(string key)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Double |     |

#### SortedSetMinScoreAsync(String)

获取指定Key中最小Score值

##### Declaration

```
public async Task<double> SortedSetMinScoreAsync(string key)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Double&gt; |     |

#### SortedSetRangeByRank&lt;T&gt;(String, Int64, Int64, Boolean)

获取从 start 开始的 stop 条数据

##### Declaration

```
public List<T> SortedSetRangeByRank<T>(string key, long start = 0L, long stop = -1L, bool desc = false)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| System.Int64 | start | 起始数 |
| System.Int64 | stop | \-1表示到结束，0为1条 |
| System.Boolean | desc | 是否按降序排列 |

##### Returns

| Type | Description |
| --- | --- |
| System.Collections.Generic.List&lt;T&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### SortedSetRangeByRankAsync&lt;T&gt;(String, Int64, Int64, Boolean)

获取从 start 开始的 stop 条数据

##### Declaration

```
public async Task<List<T>> SortedSetRangeByRankAsync<T>(string key, long start = 0L, long stop = -1L, bool desc = false)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| System.Int64 | start | 起始数 |
| System.Int64 | stop | \-1表示到结束，0为1条 |
| System.Boolean | desc | 是否按降序排列 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Collections.Generic.List<T&gt;> |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### SortedSetRangeByRankWithScores&lt;T&gt;(String, Int64, Int64, Boolean)

获取从 start 开始的 stop 条数据包含Score，返回数据格式：Key=值，Value = Score

##### Declaration

```
public Dictionary<T, double> SortedSetRangeByRankWithScores<T>(string key, long start = 0L, long stop = -1L, bool desc = false)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| System.Int64 | start | 起始数 |
| System.Int64 | stop | \-1表示到结束，0为1条 |
| System.Boolean | desc | 是否按降序排列 |

##### Returns

| Type | Description |
| --- | --- |
| System.Collections.Generic.Dictionary&lt;T, System.Double&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### SortedSetRangeByRankWithScoresAsync&lt;T&gt;(String, Int64, Int64, Boolean)

获取从 start 开始的 stop 条数据包含Score，返回数据格式：Key=值，Value = Score

##### Declaration

```
public async Task<Dictionary<T, double>> SortedSetRangeByRankWithScoresAsync<T>(string key, long start = 0L, long stop = -1L, bool desc = false)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| System.Int64 | start | 起始数 |
| System.Int64 | stop | \-1表示到结束，0为1条 |
| System.Boolean | desc | 是否按降序排列 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Collections.Generic.Dictionary<T, System.Double&gt;> |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### SortedSetRangeByScore&lt;T&gt;(String, Double, Double, Boolean)

根据Score排序 获取从 start 开始的 stop 条数据

##### Declaration

```
public List<T> SortedSetRangeByScore<T>(string key, double start = 0, double stop = -1, bool desc = false)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| System.Double | start | 起始数 |
| System.Double | stop | \-1表示到结束，0为1条 |
| System.Boolean | desc | 是否按降序排列 |

##### Returns

| Type | Description |
| --- | --- |
| System.Collections.Generic.List&lt;T&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### SortedSetRangeByScoreAsync&lt;T&gt;(String, Double, Double, Boolean)

根据Score排序 获取从 start 开始的 stop 条数据

##### Declaration

```
public async Task<List<T>> SortedSetRangeByScoreAsync<T>(string key, double start = 0, double stop = -1, bool desc = false)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| System.Double | start | 起始数 |
| System.Double | stop | \-1表示到结束，0为1条 |
| System.Boolean | desc | 是否按降序排列 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Collections.Generic.List<T&gt;> |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### SortedSetRangeByScoreWithScores&lt;T&gt;(String, Double, Double, Boolean)

根据Score排序 获取从 start 开始的 stop 条数据包含Score，返回数据格式：Key=值，Value = Score

##### Declaration

```
public Dictionary<T, double> SortedSetRangeByScoreWithScores<T>(string key, double start = 0, double stop = -1, bool desc = false)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| System.Double | start | 起始数 |
| System.Double | stop | \-1表示到结束，0为1条 |
| System.Boolean | desc | 是否按降序排列 |

##### Returns

| Type | Description |
| --- | --- |
| System.Collections.Generic.Dictionary&lt;T, System.Double&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### SortedSetRangeByScoreWithScoresAsync&lt;T&gt;(String, Double, Double, Boolean)

根据Score排序 获取从 start 开始的 stop 条数据包含Score，返回数据格式：Key=值，Value = Score

##### Declaration

```
public async Task<Dictionary<T, double>> SortedSetRangeByScoreWithScoresAsync<T>(string key, double start = 0, double stop = -1, bool desc = false)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| System.Double | start | 起始数 |
| System.Double | stop | \-1表示到结束，0为1条 |
| System.Boolean | desc | 是否按降序排列 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Collections.Generic.Dictionary<T, System.Double&gt;> |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### SortedSetRangeByValue&lt;T&gt;(String, T, T)

获取指定起始值到结束值的数据

##### Declaration

```
public List<T> SortedSetRangeByValue<T>(string key, T startValue, T endValue)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| T   | startValue | 起始值 |
| T   | endValue | 结束值 |

##### Returns

| Type | Description |
| --- | --- |
| System.Collections.Generic.List&lt;T&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### SortedSetRangeByValueAsync&lt;T&gt;(String, T, T)

获取指定起始值到结束值的数据

##### Declaration

```
public async Task<List<T>> SortedSetRangeByValueAsync<T>(string key, T startValue, T endValue)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| T   | startValue | 起始值 |
| T   | endValue | 结束值 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Collections.Generic.List<T&gt;> |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### SortedSetRemove&lt;T&gt;(String, T\[\])

删除Key中指定的值

##### Declaration

```
public long SortedSetRemove<T>(string key, params T[] value)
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

#### SortedSetRemoveAsync&lt;T&gt;(String, T\[\])

删除Key中指定的值

##### Declaration

```
public async Task<long> SortedSetRemoveAsync<T>(string key, params T[] value)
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

#### SortedSetRemoveRangeByRank(String, Int64, Int64)

删除 从 start 开始的 stop 条数据

##### Declaration

```
public long SortedSetRemoveRangeByRank(string key, long start, long stop)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| System.Int64 | start |     |
| System.Int64 | stop |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Int64 |     |

#### SortedSetRemoveRangeByRankAsync(String, Int64, Int64)

删除 从 start 开始的 stop 条数据

##### Declaration

```
public async Task<long> SortedSetRemoveRangeByRankAsync(string key, long start, long stop)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| System.Int64 | start |     |
| System.Int64 | stop |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Int64&gt; |     |

#### SortedSetRemoveRangeByScore(String, Double, Double)

根据排序分数Score，删除从 start 开始的 stop 条数据

##### Declaration

```
public long SortedSetRemoveRangeByScore(string key, double start, double stop)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| System.Double | start |     |
| System.Double | stop |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Int64 |     |

#### SortedSetRemoveRangeByScoreAsync(String, Double, Double)

根据排序分数Score，删除从 start 开始的 stop 条数据

##### Declaration

```
public async Task<long> SortedSetRemoveRangeByScoreAsync(string key, double start, double stop)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| System.Double | start |     |
| System.Double | stop |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Int64&gt; |     |

#### SortedSetRemoveRangeByValue&lt;T&gt;(String, T, T)

删除指定起始值到结束值的数据

##### Declaration

```
public long SortedSetRemoveRangeByValue<T>(string key, T startValue, T endValue)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| T   | startValue | 起始值 |
| T   | endValue | 结束值 |

##### Returns

| Type | Description |
| --- | --- |
| System.Int64 |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### SortedSetRemoveRangeByValueAsync&lt;T&gt;(String, T, T)

删除指定起始值到结束值的数据

##### Declaration

```
public async Task<long> SortedSetRemoveRangeByValueAsync<T>(string key, T startValue, T endValue)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| T   | startValue | 起始值 |
| T   | endValue | 结束值 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Int64&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### SortedSetScore&lt;T&gt;(String, T)

获取指定Key的排序Score值

##### Declaration

```
public double? SortedSetScore<T>(string key, T value)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| T   | value |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Nullable&lt;System.Double&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### SortedSetScoreAsync&lt;T&gt;(String, T)

获取指定Key的排序Score值

##### Declaration

```
public async Task<double?> SortedSetScoreAsync<T>(string key, T value)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | key |     |
| T   | value |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Nullable<System.Double&gt;> |     |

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