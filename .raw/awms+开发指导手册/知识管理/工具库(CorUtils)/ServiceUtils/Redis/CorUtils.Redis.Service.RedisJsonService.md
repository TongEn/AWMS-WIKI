# CorUtils.Redis.Service.RedisJsonService

﻿

Toggle navigation

![](../logo.svg)

- 

[Show / Hide Table of Contents](#sidetoggle)

# Class RedisJsonService

key-value 键值对:value是Json

##### Inheritance

System.Object

[RedisHelper](CorUtils.Redis.RedisHelper.html)

RedisJsonService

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
public class RedisJsonService : RedisHelper
```

### Constructors

#### RedisJsonService(Nullable&lt;Int32&gt;)

初始化Redis的String数据结构操作

##### Declaration

```
public RedisJsonService(int? dbNum = null)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Nullable&lt;System.Int32&gt; | dbNum | 操作的数据库索引0-64(需要在conf文件中配置) |

### Methods

#### JsonSet(List&lt;RedisBasedObject&gt;)

批量JsonSet

##### Declaration

```
public bool JsonSet(List<RedisBasedObject> list)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.List&lt;RedisBasedObject&gt; | list | 待更新的List |

##### Returns

| Type | Description |
| --- | --- |
| System.Boolean |     |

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