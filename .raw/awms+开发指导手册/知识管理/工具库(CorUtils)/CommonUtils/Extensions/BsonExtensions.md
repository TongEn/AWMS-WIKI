# BsonExtensions

# Class BsonExtensions

###### **Namespace**: [CorUtils.CommonUtils.Extensions](CorUtils.CommonUtils.Extensions.html)

###### **Assembly**: CorUtils.dll

##### Syntax

```
public static class BsonExtensions
```

### Methods

#### GetValueByPath(BsonDocument, String)

##### Declaration

```
public static BsonValue GetValueByPath(this BsonDocument doc, string path)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| BsonDocument | doc |     |
| System.String | path |     |

##### Returns

| Type | Description |
| --- | --- |
| BsonValue |     |

#### ToDateTime(BsonDocument, String)

##### Declaration

```
public static DateTime? ToDateTime(this BsonDocument doc, string colName)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| BsonDocument | doc |     |
| System.String | colName |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Nullable&lt;DateTime&gt; |     |

#### ToInt(BsonValue)

##### Declaration

```
public static int ToInt(this BsonValue value)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| BsonValue | value |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Int32 |     |

#### ToNotNullString(BsonValue)

##### Declaration

```
public static string ToNotNullString(this BsonValue value)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| BsonValue | value |     |

##### Returns

| Type | Description |
| --- | --- |
| System.String |     |