# CorUtils.MongoDBClient.MongoDbClient

﻿

Toggle navigation

![](../logo.svg)

- 

[Show / Hide Table of Contents](#sidetoggle)

# Class MongoDbClient

##### Inheritance

System.Object

MongoDbClient

##### Inherited Members

System.Object.Equals(System.Object)

System.Object.Equals(System.Object, System.Object)

System.Object.GetHashCode()

System.Object.GetType()

System.Object.MemberwiseClone()

System.Object.ReferenceEquals(System.Object, System.Object)

System.Object.ToString()

###### **Namespace**: [CorUtils.MongoDBClient](CorUtils.MongoDBClient.html)

###### **Assembly**: CorUtils.dll

##### Syntax

```
public class MongoDbClient
```

### Properties

#### Client

##### Declaration

```
public MongoClient Client { get; set; }
```

##### Property Value

| Type | Description |
| --- | --- |
| MongoDB.Driver.MongoClient |     |

#### Database

##### Declaration

```
public IMongoDatabase Database { get; set; }
```

##### Property Value

| Type | Description |
| --- | --- |
| MongoDB.Driver.IMongoDatabase |     |

### Methods

#### Any(String, FilterDefinition&lt;BsonDocument&gt;)

判断是否存在符合条件的数据

##### Declaration

```
public bool Any(string collName, FilterDefinition<BsonDocument> filter)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collName | 表名  |
| MongoDB.Driver.FilterDefinition&lt;MongoDB.Bson.BsonDocument&gt; | filter | 条件  |

##### Returns

| Type | Description |
| --- | --- |
| System.Boolean |     |

#### Any&lt;T&gt;(String, FilterDefinition&lt;T&gt;)

判断是否存在符合条件的数据

##### Declaration

```
public bool Any<T>(string collName, FilterDefinition<T> filter)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collName | 表名  |
| MongoDB.Driver.FilterDefinition&lt;T&gt; | filter | 条件  |

##### Returns

| Type | Description |
| --- | --- |
| System.Boolean |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### AnyAsync(String, FilterDefinition&lt;BsonDocument&gt;)

判断是否存在符合条件的数据

##### Declaration

```
public async Task<bool> AnyAsync(string collName, FilterDefinition<BsonDocument> filter)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collName | 表名  |
| MongoDB.Driver.FilterDefinition&lt;MongoDB.Bson.BsonDocument&gt; | filter | 条件  |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Boolean&gt; |     |

#### AnyAsync&lt;T&gt;(String, FilterDefinition&lt;T&gt;)

判断是否存在符合条件的数据

##### Declaration

```
public async Task<bool> AnyAsync<T>(string collName, FilterDefinition<T> filter)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collName | 表名  |
| MongoDB.Driver.FilterDefinition&lt;T&gt; | filter | 条件  |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Boolean&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### BulkInsert(String, IEnumerable&lt;WriteModel<BsonDocument&gt;>)

大批量插入数据

##### Declaration

```
public List<WriteModel<BsonDocument>> BulkInsert(string collection, IEnumerable<WriteModel<BsonDocument>> list)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collection | 表名  |
| System.Collections.Generic.IEnumerable&lt;MongoDB.Driver.WriteModel<MongoDB.Bson.BsonDocument&gt;> | list | Bson数据集合 |

##### Returns

| Type | Description |
| --- | --- |
| System.Collections.Generic.List&lt;MongoDB.Driver.WriteModel<MongoDB.Bson.BsonDocument&gt;> |     |

#### BulkInsert&lt;T&gt;(String, IEnumerable&lt;WriteModel<T&gt;>)

大批量插入数据

##### Declaration

```
public List<WriteModel<T>> BulkInsert<T>(string collection, IEnumerable<WriteModel<T>> list)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collection | 表名  |
| System.Collections.Generic.IEnumerable&lt;MongoDB.Driver.WriteModel<T&gt;> | list | 数据集合 |

##### Returns

| Type | Description |
| --- | --- |
| System.Collections.Generic.List&lt;MongoDB.Driver.WriteModel<T&gt;> |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### BulkInsertAsync(String, IEnumerable&lt;WriteModel<BsonDocument&gt;>)

大批量插入数据

##### Declaration

```
public async Task<List<WriteModel<BsonDocument>>> BulkInsertAsync(string collection, IEnumerable<WriteModel<BsonDocument>> list)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collection | 表名  |
| System.Collections.Generic.IEnumerable&lt;MongoDB.Driver.WriteModel<MongoDB.Bson.BsonDocument&gt;> | list | Bson数据集合 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Collections.Generic.List<MongoDB.Driver.WriteModel<MongoDB.Bson.BsonDocument&gt;>> |     |

#### BulkInsertAsync&lt;T&gt;(String, IEnumerable&lt;WriteModel<T&gt;>)

大批量插入数据

##### Declaration

```
public async Task<List<WriteModel<T>>> BulkInsertAsync<T>(string collection, IEnumerable<WriteModel<T>> list)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collection | 表名  |
| System.Collections.Generic.IEnumerable&lt;MongoDB.Driver.WriteModel<T&gt;> | list | 数据集合 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Collections.Generic.List<MongoDB.Driver.WriteModel<T&gt;>> |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### CreateIndex(String, String, Boolean)

创建索引

##### Declaration

```
public string CreateIndex(string collection, string index, bool asc = true)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collection | 集合名 |
| System.String | index | 索引键 |
| System.Boolean | asc |     |

##### Returns

| Type | Description |
| --- | --- |
| System.String |     |

#### CreateIndex&lt;T&gt;(String, String, Expression&lt;Func<T, Object&gt;>, Boolean)

创建索引

##### Declaration

```
public string CreateIndex<T>(string collection, string index, Expression<Func<T, object>> key, bool asc = true)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collection | 集合名 |
| System.String | index | 索引键 |
| System.Linq.Expressions.Expression&lt;System.Func<T, System.Object&gt;> | key |     |
| System.Boolean | asc |     |

##### Returns

| Type | Description |
| --- | --- |
| System.String |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### CreateIndexAsync(String, String, Boolean)

创建索引

##### Declaration

```
public async Task<string> CreateIndexAsync(string collection, string index, bool asc = true)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collection | 集合名 |
| System.String | index | 索引键 |
| System.Boolean | asc |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.String&gt; |     |

#### CreateIndexAsync&lt;T&gt;(String, String, Expression&lt;Func<T, Object&gt;>, Boolean)

创建索引

##### Declaration

```
public async Task<string> CreateIndexAsync<T>(string collection, string index, Expression<Func<T, object>> key, bool asc = true)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collection | 集合名 |
| System.String | index | 索引键 |
| System.Linq.Expressions.Expression&lt;System.Func<T, System.Object&gt;> | key |     |
| System.Boolean | asc |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.String&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### Delete(String, BsonDocument)

按BsonDocument条件删除

##### Declaration

```
public long Delete(string collection, BsonDocument document)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collection | 集合名称 |
| MongoDB.Bson.BsonDocument | document | 文档  |

##### Returns

| Type | Description |
| --- | --- |
| System.Int64 |     |

#### Delete(String, FilterDefinition&lt;BsonDocument&gt;)

按检索条件删除 建议用Builders&lt;T&gt;构建复杂的查询条件

##### Declaration

```
public long Delete(string collName, FilterDefinition<BsonDocument> filter)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collName | 集合名称 |
| MongoDB.Driver.FilterDefinition&lt;MongoDB.Bson.BsonDocument&gt; | filter | 条件  |

##### Returns

| Type | Description |
| --- | --- |
| System.Int64 |     |

#### Delete(String, Expression&lt;Func<BsonDocument, Boolean&gt;>)

按条件表达式删除

##### Declaration

```
public long Delete(string collName, Expression<Func<BsonDocument, bool>> predicate)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collName | 集合名称 |
| System.Linq.Expressions.Expression&lt;System.Func<MongoDB.Bson.BsonDocument, System.Boolean&gt;> | predicate | 条件表达式 |

##### Returns

| Type | Description |
| --- | --- |
| System.Int64 |     |

#### Delete(String, String)

按json字符串删除

##### Declaration

```
public long Delete(string collName, string json)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collName | 集合名称 |
| System.String | json | json字符串 |

##### Returns

| Type | Description |
| --- | --- |
| System.Int64 |     |

#### Delete&lt;T&gt;(String, BsonDocument)

按BsonDocument条件删除

##### Declaration

```
public long Delete<T>(string collection, BsonDocument document)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collection | 集合名称 |
| MongoDB.Bson.BsonDocument | document | 文档  |

##### Returns

| Type | Description |
| --- | --- |
| System.Int64 |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### Delete&lt;T&gt;(String, FilterDefinition&lt;T&gt;)

按检索条件删除 建议用Builders&lt;T&gt;构建复杂的查询条件

##### Declaration

```
public long Delete<T>(string collName, FilterDefinition<T> filter)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collName | 集合名称 |
| MongoDB.Driver.FilterDefinition&lt;T&gt; | filter | 条件  |

##### Returns

| Type | Description |
| --- | --- |
| System.Int64 |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### Delete&lt;T&gt;(String, Expression&lt;Func<T, Boolean&gt;>)

按条件表达式删除

##### Declaration

```
public long Delete<T>(string collName, Expression<Func<T, bool>> predicate)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collName | 集合名称 |
| System.Linq.Expressions.Expression&lt;System.Func<T, System.Boolean&gt;> | predicate | 条件表达式 |

##### Returns

| Type | Description |
| --- | --- |
| System.Int64 |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### Delete&lt;T&gt;(String, String)

按json字符串删除

##### Declaration

```
public long Delete<T>(string collName, string json)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collName | 集合名称 |
| System.String | json | json字符串 |

##### Returns

| Type | Description |
| --- | --- |
| System.Int64 |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### DeleteAsync(String, BsonDocument)

按BsonDocument条件删除

##### Declaration

```
public async Task<long> DeleteAsync(string collection, BsonDocument document)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collection | 集合名称 |
| MongoDB.Bson.BsonDocument | document | 文档  |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Int64&gt; |     |

#### DeleteAsync(String, FilterDefinition&lt;BsonDocument&gt;)

按检索条件删除 建议用Builders&lt;T&gt;构建复杂的查询条件

##### Declaration

```
public async Task<long> DeleteAsync(string collName, FilterDefinition<BsonDocument> filter)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collName | 集合名称 |
| MongoDB.Driver.FilterDefinition&lt;MongoDB.Bson.BsonDocument&gt; | filter | 条件  |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Int64&gt; |     |

#### DeleteAsync(String, Expression&lt;Func<BsonDocument, Boolean&gt;>)

按条件表达式删除

##### Declaration

```
public async Task<long> DeleteAsync(string collName, Expression<Func<BsonDocument, bool>> predicate)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collName | 集合名称 |
| System.Linq.Expressions.Expression&lt;System.Func<MongoDB.Bson.BsonDocument, System.Boolean&gt;> | predicate | 条件表达式 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Int64&gt; |     |

#### DeleteAsync(String, String)

按json字符串删除

##### Declaration

```
public async Task<long> DeleteAsync(string collName, string json)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collName | 集合名称 |
| System.String | json | json字符串 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Int64&gt; |     |

#### DeleteAsync&lt;T&gt;(String, BsonDocument)

按BsonDocument条件删除

##### Declaration

```
public async Task<long> DeleteAsync<T>(string collection, BsonDocument document)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collection | 集合名称 |
| MongoDB.Bson.BsonDocument | document | 文档  |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Int64&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### DeleteAsync&lt;T&gt;(String, FilterDefinition&lt;T&gt;)

按检索条件删除 建议用Builders&lt;T&gt;构建复杂的查询条件

##### Declaration

```
public async Task<long> DeleteAsync<T>(string collName, FilterDefinition<T> filter)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collName | 集合名称 |
| MongoDB.Driver.FilterDefinition&lt;T&gt; | filter | 条件  |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Int64&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### DeleteAsync&lt;T&gt;(String, Expression&lt;Func<T, Boolean&gt;>)

按条件表达式删除

##### Declaration

```
public async Task<long> DeleteAsync<T>(string collName, Expression<Func<T, bool>> predicate)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collName | 集合名称 |
| System.Linq.Expressions.Expression&lt;System.Func<T, System.Boolean&gt;> | predicate | 条件表达式 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Int64&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### DeleteAsync&lt;T&gt;(String, String)

按json字符串删除

##### Declaration

```
public async Task<long> DeleteAsync<T>(string collName, string json)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collName | 集合名称 |
| System.String | json | json字符串 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Int64&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### DeleteMany(String, BsonDocument)

按BsonDocument条件删除

##### Declaration

```
public long DeleteMany(string collection, BsonDocument document)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collection | 集合名称 |
| MongoDB.Bson.BsonDocument | document | 文档  |

##### Returns

| Type | Description |
| --- | --- |
| System.Int64 |     |

#### DeleteMany(String, FilterDefinition&lt;BsonDocument&gt;)

按检索条件删除 建议用Builders&lt;T&gt;构建复杂的查询条件

##### Declaration

```
public long DeleteMany(string collName, FilterDefinition<BsonDocument> filter)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collName | 集合名称 |
| MongoDB.Driver.FilterDefinition&lt;MongoDB.Bson.BsonDocument&gt; | filter | 条件  |

##### Returns

| Type | Description |
| --- | --- |
| System.Int64 |     |

#### DeleteMany(String, Expression&lt;Func<BsonDocument, Boolean&gt;>)

按条件表达式删除

##### Declaration

```
public long DeleteMany(string collName, Expression<Func<BsonDocument, bool>> predicate)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collName | 集合名称 |
| System.Linq.Expressions.Expression&lt;System.Func<MongoDB.Bson.BsonDocument, System.Boolean&gt;> | predicate | 条件表达式 |

##### Returns

| Type | Description |
| --- | --- |
| System.Int64 |     |

#### DeleteMany(String, String)

按json字符串删除

##### Declaration

```
public long DeleteMany(string collName, string json)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collName | 集合名称 |
| System.String | json | json字符串 |

##### Returns

| Type | Description |
| --- | --- |
| System.Int64 |     |

#### DeleteMany&lt;T&gt;(String, BsonDocument)

按BsonDocument条件删除

##### Declaration

```
public long DeleteMany<T>(string collection, BsonDocument document)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collection | 集合名称 |
| MongoDB.Bson.BsonDocument | document | 文档  |

##### Returns

| Type | Description |
| --- | --- |
| System.Int64 |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### DeleteMany&lt;T&gt;(String, FilterDefinition&lt;T&gt;)

按检索条件删除 建议用Builders&lt;T&gt;构建复杂的查询条件

##### Declaration

```
public long DeleteMany<T>(string collName, FilterDefinition<T> filter)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collName | 集合名称 |
| MongoDB.Driver.FilterDefinition&lt;T&gt; | filter | 条件  |

##### Returns

| Type | Description |
| --- | --- |
| System.Int64 |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### DeleteMany&lt;T&gt;(String, Expression&lt;Func<T, Boolean&gt;>)

按条件表达式删除

##### Declaration

```
public long DeleteMany<T>(string collName, Expression<Func<T, bool>> predicate)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collName | 集合名称 |
| System.Linq.Expressions.Expression&lt;System.Func<T, System.Boolean&gt;> | predicate | 条件表达式 |

##### Returns

| Type | Description |
| --- | --- |
| System.Int64 |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### DeleteMany&lt;T&gt;(String, String)

按json字符串删除

##### Declaration

```
public long DeleteMany<T>(string collName, string json)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collName | 集合名称 |
| System.String | json | json字符串 |

##### Returns

| Type | Description |
| --- | --- |
| System.Int64 |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### DeleteManyAsync(String, BsonDocument)

按BsonDocument条件删除

##### Declaration

```
public async Task<long> DeleteManyAsync(string collection, BsonDocument document)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collection | 集合名称 |
| MongoDB.Bson.BsonDocument | document | 文档  |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Int64&gt; |     |

#### DeleteManyAsync(String, FilterDefinition&lt;BsonDocument&gt;)

按检索条件删除 建议用Builders&lt;T&gt;构建复杂的查询条件

##### Declaration

```
public async Task<long> DeleteManyAsync(string collName, FilterDefinition<BsonDocument> filter)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collName | 集合名称 |
| MongoDB.Driver.FilterDefinition&lt;MongoDB.Bson.BsonDocument&gt; | filter | 条件  |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Int64&gt; |     |

#### DeleteManyAsync(String, Expression&lt;Func<BsonDocument, Boolean&gt;>)

按条件表达式删除

##### Declaration

```
public async Task<long> DeleteManyAsync(string collName, Expression<Func<BsonDocument, bool>> predicate)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collName | 集合名称 |
| System.Linq.Expressions.Expression&lt;System.Func<MongoDB.Bson.BsonDocument, System.Boolean&gt;> | predicate | 条件表达式 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Int64&gt; |     |

#### DeleteManyAsync(String, String)

按json字符串删除

##### Declaration

```
public async Task<long> DeleteManyAsync(string collName, string json)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collName | 集合名称 |
| System.String | json | json字符串 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Int64&gt; |     |

#### DeleteManyAsync&lt;T&gt;(String, BsonDocument)

按BsonDocument条件删除

##### Declaration

```
public async Task<long> DeleteManyAsync<T>(string collection, BsonDocument document)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collection | 集合名称 |
| MongoDB.Bson.BsonDocument | document | 文档  |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Int64&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### DeleteManyAsync&lt;T&gt;(String, FilterDefinition&lt;T&gt;)

按检索条件删除 建议用Builders&lt;T&gt;构建复杂的查询条件

##### Declaration

```
public async Task<long> DeleteManyAsync<T>(string collName, FilterDefinition<T> filter)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collName | 集合名称 |
| MongoDB.Driver.FilterDefinition&lt;T&gt; | filter | 条件  |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Int64&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### DeleteManyAsync&lt;T&gt;(String, Expression&lt;Func<T, Boolean&gt;>)

按条件表达式删除

##### Declaration

```
public async Task<long> DeleteManyAsync<T>(string collName, Expression<Func<T, bool>> predicate)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collName | 集合名称 |
| System.Linq.Expressions.Expression&lt;System.Func<T, System.Boolean&gt;> | predicate | 条件表达式 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Int64&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### DeleteManyAsync&lt;T&gt;(String, String)

按json字符串删除

##### Declaration

```
public async Task<long> DeleteManyAsync<T>(string collName, string json)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collName | 集合名称 |
| System.String | json | json字符串 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Int64&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### DeleteOne(String, Expression&lt;Func<BsonDocument, Boolean&gt;>)

删除一条记录

##### Declaration

```
public BsonDocument DeleteOne(string collName, Expression<Func<BsonDocument, bool>> filter)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collName | 表名  |
| System.Linq.Expressions.Expression&lt;System.Func<MongoDB.Bson.BsonDocument, System.Boolean&gt;> | filter | 条件  |

##### Returns

| Type | Description |
| --- | --- |
| MongoDB.Bson.BsonDocument |     |

#### DeleteOne&lt;T&gt;(String, Expression&lt;Func<T, Boolean&gt;>)

删除一条记录

##### Declaration

```
public T DeleteOne<T>(string collName, Expression<Func<T, bool>> filter)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collName | 表名  |
| System.Linq.Expressions.Expression&lt;System.Func<T, System.Boolean&gt;> | filter | 条件  |

##### Returns

| Type | Description |
| --- | --- |
| T   |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### DeleteOneAsync(String, Expression&lt;Func<BsonDocument, Boolean&gt;>)

删除一条记录

##### Declaration

```
public async Task<BsonDocument> DeleteOneAsync(string collName, Expression<Func<BsonDocument, bool>> filter)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collName | 表名  |
| System.Linq.Expressions.Expression&lt;System.Func<MongoDB.Bson.BsonDocument, System.Boolean&gt;> | filter | 条件  |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;MongoDB.Bson.BsonDocument&gt; |     |

#### DeleteOneAsync&lt;T&gt;(String, Expression&lt;Func<T, Boolean&gt;>)

删除一条记录

##### Declaration

```
public async Task<T> DeleteOneAsync<T>(string collName, Expression<Func<T, bool>> filter)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collName | 表名  |
| System.Linq.Expressions.Expression&lt;System.Func<T, System.Boolean&gt;> | filter | 条件  |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;T&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### DropIndex(String, String)

删除索引

##### Declaration

```
public void DropIndex(string collection, string index)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collection | 集合名 |
| System.String | index | 索引键 |

#### DropIndexAsync(String, String)

删除索引

##### Declaration

```
public Task DropIndexAsync(string collection, string index)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collection | 集合名 |
| System.String | index | 索引键 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task |     |

#### Get(String, FilterDefinition&lt;BsonDocument&gt;)

获取一条数据

##### Declaration

```
public BsonDocument Get(string collName, FilterDefinition<BsonDocument> filter)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collName | 表名  |
| MongoDB.Driver.FilterDefinition&lt;MongoDB.Bson.BsonDocument&gt; | filter | 条件  |

##### Returns

| Type | Description |
| --- | --- |
| MongoDB.Bson.BsonDocument |     |

#### Get&lt;T&gt;(String, FilterDefinition&lt;T&gt;)

获取一条数据

##### Declaration

```
public T Get<T>(string collName, FilterDefinition<T> filter)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collName | 表名  |
| MongoDB.Driver.FilterDefinition&lt;T&gt; | filter | 条件  |

##### Returns

| Type | Description |
| --- | --- |
| T   |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### GetAsync(String, FilterDefinition&lt;BsonDocument&gt;)

获取一条数据

##### Declaration

```
public async Task<BsonDocument> GetAsync(string collName, FilterDefinition<BsonDocument> filter)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collName | 表名  |
| MongoDB.Driver.FilterDefinition&lt;MongoDB.Bson.BsonDocument&gt; | filter | 条件  |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;MongoDB.Bson.BsonDocument&gt; |     |

#### GetAsync&lt;T&gt;(String, FilterDefinition&lt;T&gt;)

获取一条数据

##### Declaration

```
public async Task<T> GetAsync<T>(string collName, FilterDefinition<T> filter)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collName | 表名  |
| MongoDB.Driver.FilterDefinition&lt;T&gt; | filter | 条件  |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;T&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### GetCollection&lt;T&gt;(String)

获取表

##### Declaration

```
public IMongoCollection<T> GetCollection<T>(string collection)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collection | 表名  |

##### Returns

| Type | Description |
| --- | --- |
| MongoDB.Driver.IMongoCollection&lt;T&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### GetInstance(String, String)

获取mongo单例

##### Declaration

```
public static MongoDbClient GetInstance(string url, string database)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | url | 连接字符串 |
| System.String | database | 数据库 |

##### Returns

| Type | Description |
| --- | --- |
| [MongoDbClient](CorUtils.MongoDBClient.MongoDbClient.html) |     |

#### GetMany(String, FilterDefinition&lt;BsonDocument&gt;)

获取多条数据

##### Declaration

```
public IEnumerable<BsonDocument> GetMany(string collName, FilterDefinition<BsonDocument> filter)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collName | 表名  |
| MongoDB.Driver.FilterDefinition&lt;MongoDB.Bson.BsonDocument&gt; | filter | 条件  |

##### Returns

| Type | Description |
| --- | --- |
| System.Collections.Generic.IEnumerable&lt;MongoDB.Bson.BsonDocument&gt; |     |

#### GetMany&lt;T&gt;(String, FilterDefinition&lt;T&gt;)

获取多条数据

##### Declaration

```
public IEnumerable<T> GetMany<T>(string collName, FilterDefinition<T> filter)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collName | 表名  |
| MongoDB.Driver.FilterDefinition&lt;T&gt; | filter | 条件  |

##### Returns

| Type | Description |
| --- | --- |
| System.Collections.Generic.IEnumerable&lt;T&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### GetManyAsync(String, FilterDefinition&lt;BsonDocument&gt;)

获取多条数据

##### Declaration

```
public async Task<IEnumerable<BsonDocument>> GetManyAsync(string collName, FilterDefinition<BsonDocument> filter)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collName | 表名  |
| MongoDB.Driver.FilterDefinition&lt;MongoDB.Bson.BsonDocument&gt; | filter | 条件  |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Collections.Generic.IEnumerable<MongoDB.Bson.BsonDocument&gt;> |     |

#### GetManyAsync&lt;T&gt;(String, FilterDefinition&lt;T&gt;)

获取多条数据

##### Declaration

```
public async Task<IEnumerable<T>> GetManyAsync<T>(string collName, FilterDefinition<T> filter)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collName | 表名  |
| MongoDB.Driver.FilterDefinition&lt;T&gt; | filter | 条件  |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Collections.Generic.IEnumerable<T&gt;> |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### GetQueryable(String)

查询，复杂查询直接用Linq处理

##### Declaration

```
public IMongoQueryable<BsonDocument> GetQueryable(string collName)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collName | 集合名称 |

##### Returns

| Type | Description |
| --- | --- |
| MongoDB.Driver.Linq.IMongoQueryable&lt;MongoDB.Bson.BsonDocument&gt; | 要查询的对象 |

#### GetQueryable&lt;T&gt;(String)

查询，复杂查询直接用Linq处理

##### Declaration

```
public IMongoQueryable<T> GetQueryable<T>(string collName)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collName | 集合名称 |

##### Returns

| Type | Description |
| --- | --- |
| MongoDB.Driver.Linq.IMongoQueryable&lt;T&gt; | 要查询的对象 |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### InsertMany(String, IEnumerable&lt;BsonDocument&gt;)

插入多条数据

##### Declaration

```
public void InsertMany(string collection, IEnumerable<BsonDocument> list)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collection | 表名  |
| System.Collections.Generic.IEnumerable&lt;MongoDB.Bson.BsonDocument&gt; | list | Bson集合 |

#### InsertMany&lt;T&gt;(String, IEnumerable&lt;T&gt;)

插入多条数据

##### Declaration

```
public void InsertMany<T>(string collection, IEnumerable<T> list)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collection | 表名  |
| System.Collections.Generic.IEnumerable&lt;T&gt; | list | 集合  |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### InsertManyAsync(String, IEnumerable&lt;BsonDocument&gt;)

插入多条数据

##### Declaration

```
public Task InsertManyAsync(string collection, IEnumerable<BsonDocument> list)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collection | 表名  |
| System.Collections.Generic.IEnumerable&lt;MongoDB.Bson.BsonDocument&gt; | list | Bson集合 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task |     |

#### InsertManyAsync&lt;T&gt;(String, IEnumerable&lt;T&gt;)

插入多条数据

##### Declaration

```
public Task InsertManyAsync<T>(string collection, IEnumerable<T> list)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collection | 表名  |
| System.Collections.Generic.IEnumerable&lt;T&gt; | list | 集合  |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### InsertOne(String, BsonDocument)

插入一条数据

##### Declaration

```
public void InsertOne(string collection, BsonDocument doc)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collection | 表名  |
| MongoDB.Bson.BsonDocument | doc | 文档  |

#### InsertOne&lt;T&gt;(String, T)

插入一条数据

##### Declaration

```
public void InsertOne<T>(string collection, T t)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collection | 表名  |
| T   | t   | 数据  |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### InsertOneAsync(String, BsonDocument)

插入一条数据

##### Declaration

```
public Task InsertOneAsync(string collection, BsonDocument doc)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collection | 表名  |
| MongoDB.Bson.BsonDocument | doc | 文档  |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task |     |

#### InsertOneAsync&lt;T&gt;(String, T)

插入一条数据

##### Declaration

```
public Task InsertOneAsync<T>(string collection, T t)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collection | 表名  |
| T   | t   | 数据  |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### ThreadLocalInstance(String, String)

获取mongo线程内唯一对象

##### Declaration

```
public static MongoDbClient ThreadLocalInstance(string url, string database)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | url | 连接字符串 |
| System.String | database | 数据库 |

##### Returns

| Type | Description |
| --- | --- |
| [MongoDbClient](CorUtils.MongoDBClient.MongoDbClient.html) |     |

#### UpdateIndex(String, String, Boolean)

更新索引

##### Declaration

```
public string UpdateIndex(string collection, string index, bool asc = true)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collection | 集合名 |
| System.String | index | 索引键 |
| System.Boolean | asc |     |

##### Returns

| Type | Description |
| --- | --- |
| System.String |     |

#### UpdateIndex&lt;T&gt;(String, Expression&lt;Func<T, Object&gt;>, Boolean)

更新索引

##### Declaration

```
public string UpdateIndex<T>(string collection, Expression<Func<T, object>> key, bool asc = true)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collection | 集合名 |
| System.Linq.Expressions.Expression&lt;System.Func<T, System.Object&gt;> | key |     |
| System.Boolean | asc |     |

##### Returns

| Type | Description |
| --- | --- |
| System.String |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### UpdateIndexAsync(String, String, Boolean)

更新索引

##### Declaration

```
public async Task<string> UpdateIndexAsync(string collection, string index, bool asc = true)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collection | 集合名 |
| System.String | index | 索引键 |
| System.Boolean | asc |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.String&gt; |     |

#### UpdateIndexAsync&lt;T&gt;(String, Expression&lt;Func<T, Object&gt;>, Boolean)

更新索引

##### Declaration

```
public async Task<string> UpdateIndexAsync<T>(string collection, Expression<Func<T, object>> key, bool asc = true)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collection | 集合名 |
| System.Linq.Expressions.Expression&lt;System.Func<T, System.Object&gt;> | key |     |
| System.Boolean | asc |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.String&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### UpdateMany(String, Expression&lt;Func<BsonDocument, Boolean&gt;>, UpdateDefinition&lt;BsonDocument&gt;, Boolean)

修改文档

##### Declaration

```
public long UpdateMany(string collName, Expression<Func<BsonDocument, bool>> filter, UpdateDefinition<BsonDocument> update, bool upsert = false)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collName | 集合名称 |
| System.Linq.Expressions.Expression&lt;System.Func<MongoDB.Bson.BsonDocument, System.Boolean&gt;> | filter | 修改条件 |
| MongoDB.Driver.UpdateDefinition&lt;MongoDB.Bson.BsonDocument&gt; | update | 修改结果 |
| System.Boolean | upsert | 是否插入新文档（filter条件满足就更新，否则插入新文档） |

##### Returns

| Type | Description |
| --- | --- |
| System.Int64 |     |

#### UpdateMany&lt;T&gt;(String, Expression&lt;Func<T, Boolean&gt;>, UpdateDefinition&lt;T&gt;, Boolean)

修改文档

##### Declaration

```
public long UpdateMany<T>(string collName, Expression<Func<T, bool>> filter, UpdateDefinition<T> update, bool upsert = false)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collName | 集合名称 |
| System.Linq.Expressions.Expression&lt;System.Func<T, System.Boolean&gt;> | filter | 修改条件 |
| MongoDB.Driver.UpdateDefinition&lt;T&gt; | update | 修改结果 |
| System.Boolean | upsert | 是否插入新文档（filter条件满足就更新，否则插入新文档） |

##### Returns

| Type | Description |
| --- | --- |
| System.Int64 |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### UpdateManyAsync(String, Expression&lt;Func<BsonDocument, Boolean&gt;>, UpdateDefinition&lt;BsonDocument&gt;, Boolean)

修改多个文档

##### Declaration

```
public async Task<long> UpdateManyAsync(string collName, Expression<Func<BsonDocument, bool>> filter, UpdateDefinition<BsonDocument> update, bool upsert = false)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collName | 集合名称 |
| System.Linq.Expressions.Expression&lt;System.Func<MongoDB.Bson.BsonDocument, System.Boolean&gt;> | filter | 修改条件 |
| MongoDB.Driver.UpdateDefinition&lt;MongoDB.Bson.BsonDocument&gt; | update | 修改结果 |
| System.Boolean | upsert | 是否插入新文档（filter条件满足就更新，否则插入新文档） |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Int64&gt; |     |

#### UpdateManyAsync&lt;T&gt;(String, Expression&lt;Func<T, Boolean&gt;>, UpdateDefinition&lt;T&gt;, Boolean)

修改多个文档

##### Declaration

```
public async Task<long> UpdateManyAsync<T>(string collName, Expression<Func<T, bool>> filter, UpdateDefinition<T> update, bool upsert = false)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collName | 集合名称 |
| System.Linq.Expressions.Expression&lt;System.Func<T, System.Boolean&gt;> | filter | 修改条件 |
| MongoDB.Driver.UpdateDefinition&lt;T&gt; | update | 修改结果 |
| System.Boolean | upsert | 是否插入新文档（filter条件满足就更新，否则插入新文档） |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Int64&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### UpdateOne(String, Expression&lt;Func<BsonDocument, Boolean&gt;>, UpdateDefinition&lt;BsonDocument&gt;)

修改文档

##### Declaration

```
public BsonDocument UpdateOne(string collName, Expression<Func<BsonDocument, bool>> filter, UpdateDefinition<BsonDocument> update)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collName | 表名  |
| System.Linq.Expressions.Expression&lt;System.Func<MongoDB.Bson.BsonDocument, System.Boolean&gt;> | filter | 条件  |
| MongoDB.Driver.UpdateDefinition&lt;MongoDB.Bson.BsonDocument&gt; | update | 更新后的Bson数据 |

##### Returns

| Type | Description |
| --- | --- |
| MongoDB.Bson.BsonDocument |     |

#### UpdateOne(String, Expression&lt;Func<BsonDocument, Boolean&gt;>, UpdateDefinition&lt;BsonDocument&gt;, Boolean)

修改一条数据

##### Declaration

```
public UpdateResult UpdateOne(string collection, Expression<Func<BsonDocument, bool>> filter, UpdateDefinition<BsonDocument> update, bool upsert)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collection | 表名  |
| System.Linq.Expressions.Expression&lt;System.Func<MongoDB.Bson.BsonDocument, System.Boolean&gt;> | filter | 条件  |
| MongoDB.Driver.UpdateDefinition&lt;MongoDB.Bson.BsonDocument&gt; | update | 更新的数据 |
| System.Boolean | upsert | 如果它不存在是否插入文档 |

##### Returns

| Type | Description |
| --- | --- |
| MongoDB.Driver.UpdateResult |     |

#### UpdateOne&lt;T&gt;(String, Expression&lt;Func<T, Boolean&gt;>, UpdateDefinition&lt;T&gt;)

修改文档

##### Declaration

```
public T UpdateOne<T>(string collName, Expression<Func<T, bool>> filter, UpdateDefinition<T> update)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collName | 表名  |
| System.Linq.Expressions.Expression&lt;System.Func<T, System.Boolean&gt;> | filter | 条件  |
| MongoDB.Driver.UpdateDefinition&lt;T&gt; | update | 更新后的数据 |

##### Returns

| Type | Description |
| --- | --- |
| T   |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### UpdateOne&lt;T&gt;(String, Expression&lt;Func<T, Boolean&gt;>, UpdateDefinition&lt;T&gt;, Boolean)

修改一条数据

##### Declaration

```
public UpdateResult UpdateOne<T>(string collection, Expression<Func<T, bool>> filter, UpdateDefinition<T> update, bool upsert)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collection | 表名  |
| System.Linq.Expressions.Expression&lt;System.Func<T, System.Boolean&gt;> | filter | 条件  |
| MongoDB.Driver.UpdateDefinition&lt;T&gt; | update | 更新的数据 |
| System.Boolean | upsert | 如果它不存在是否插入文档 |

##### Returns

| Type | Description |
| --- | --- |
| MongoDB.Driver.UpdateResult |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### UpdateOneAsync(String, Expression&lt;Func<BsonDocument, Boolean&gt;>, UpdateDefinition&lt;BsonDocument&gt;)

修改文档

##### Declaration

```
public async Task<BsonDocument> UpdateOneAsync(string collName, Expression<Func<BsonDocument, bool>> filter, UpdateDefinition<BsonDocument> update)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collName | 表名  |
| System.Linq.Expressions.Expression&lt;System.Func<MongoDB.Bson.BsonDocument, System.Boolean&gt;> | filter | 条件  |
| MongoDB.Driver.UpdateDefinition&lt;MongoDB.Bson.BsonDocument&gt; | update | 更新后的Bson数据 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;MongoDB.Bson.BsonDocument&gt; |     |

#### UpdateOneAsync(String, Expression&lt;Func<BsonDocument, Boolean&gt;>, UpdateDefinition&lt;BsonDocument&gt;, Boolean)

修改一条数据

##### Declaration

```
public async Task<UpdateResult> UpdateOneAsync(string collection, Expression<Func<BsonDocument, bool>> filter, UpdateDefinition<BsonDocument> update, bool upsert)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collection | 表名  |
| System.Linq.Expressions.Expression&lt;System.Func<MongoDB.Bson.BsonDocument, System.Boolean&gt;> | filter | 条件  |
| MongoDB.Driver.UpdateDefinition&lt;MongoDB.Bson.BsonDocument&gt; | update | 更新的数据 |
| System.Boolean | upsert | 如果它不存在是否插入文档 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;MongoDB.Driver.UpdateResult&gt; |     |

#### UpdateOneAsync&lt;T&gt;(String, Expression&lt;Func<T, Boolean&gt;>, UpdateDefinition&lt;T&gt;)

修改文档

##### Declaration

```
public async Task<T> UpdateOneAsync<T>(string collName, Expression<Func<T, bool>> filter, UpdateDefinition<T> update)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collName | 表名  |
| System.Linq.Expressions.Expression&lt;System.Func<T, System.Boolean&gt;> | filter | 条件  |
| MongoDB.Driver.UpdateDefinition&lt;T&gt; | update | 更新后的数据 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;T&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### UpdateOneAsync&lt;T&gt;(String, Expression&lt;Func<T, Boolean&gt;>, UpdateDefinition&lt;T&gt;, Boolean)

修改一条数据

##### Declaration

```
public async Task<UpdateResult> UpdateOneAsync<T>(string collection, Expression<Func<T, bool>> filter, UpdateDefinition<T> update, bool upsert)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | collection | 表名  |
| System.Linq.Expressions.Expression&lt;System.Func<T, System.Boolean&gt;> | filter | 条件  |
| MongoDB.Driver.UpdateDefinition&lt;T&gt; | update | 更新的数据 |
| System.Boolean | upsert | 如果它不存在是否插入文档 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;MongoDB.Driver.UpdateResult&gt; |     |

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