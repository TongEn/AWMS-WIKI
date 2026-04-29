# CorUtils.IDictionaryExtensions

﻿

Toggle navigation

![](../logo.svg)

- 

[Show / Hide Table of Contents](#sidetoggle)

# Class IDictionaryExtensions

##### Inheritance

System.Object

IDictionaryExtensions

##### Inherited Members

System.Object.Equals(System.Object)

System.Object.Equals(System.Object, System.Object)

System.Object.GetHashCode()

System.Object.GetType()

System.Object.MemberwiseClone()

System.Object.ReferenceEquals(System.Object, System.Object)

System.Object.ToString()

###### **Namespace**: [CorUtils](CorUtils.html)

###### **Assembly**: CorUtils.dll

##### Syntax

```
public static class IDictionaryExtensions
```

### Methods

#### AddOrUpdate&lt;TKey, TValue&gt;(NullableConcurrentDictionary&lt;TKey, TValue&gt;, IDictionary&lt;TKey, TValue&gt;)

添加或更新键值对

##### Declaration

```
public static void AddOrUpdate<TKey, TValue>(this NullableConcurrentDictionary<TKey, TValue> this, IDictionary<TKey, TValue> that)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| [NullableConcurrentDictionary](CorUtils.Systems.NullableConcurrentDictionary-2.html)&lt;TKey, TValue&gt; | this |     |
| System.Collections.Generic.IDictionary&lt;TKey, TValue&gt; | that | 另一个字典集 |

##### Type Parameters

| Name | Description |
| --- | --- |
| TKey |     |
| TValue |     |

#### AddOrUpdate&lt;TKey, TValue&gt;(IDictionary&lt;TKey, TValue&gt;, TKey, TValue, TValue)

添加或更新键值对

##### Declaration

```
public static TValue AddOrUpdate<TKey, TValue>(this IDictionary<TKey, TValue> this, TKey key, TValue addValue, TValue updateValue)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IDictionary&lt;TKey, TValue&gt; | this |     |
| TKey | key | 键   |
| TValue | addValue | 添加时的值 |
| TValue | updateValue | 更新时的值 |

##### Returns

| Type | Description |
| --- | --- |
| TValue |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TKey |     |
| TValue |     |

#### AddOrUpdate&lt;TKey, TValue&gt;(IDictionary&lt;TKey, TValue&gt;, TKey, TValue, Func&lt;TKey, TValue, TValue&gt;)

添加或更新键值对

##### Declaration

```
public static TValue AddOrUpdate<TKey, TValue>(this IDictionary<TKey, TValue> this, TKey key, TValue addValue, Func<TKey, TValue, TValue> updateValueFactory)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IDictionary&lt;TKey, TValue&gt; | this |     |
| TKey | key | 键   |
| TValue | addValue | 添加时的值 |
| System.Func&lt;TKey, TValue, TValue&gt; | updateValueFactory | 更新时的操作 |

##### Returns

| Type | Description |
| --- | --- |
| TValue |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TKey |     |
| TValue |     |

#### AddOrUpdate&lt;TKey, TValue&gt;(IDictionary&lt;TKey, TValue&gt;, TKey, Func&lt;TKey, TValue&gt;, Func&lt;TKey, TValue, TValue&gt;)

添加或更新键值对

##### Declaration

```
public static TValue AddOrUpdate<TKey, TValue>(this IDictionary<TKey, TValue> this, TKey key, Func<TKey, TValue> addValueFactory, Func<TKey, TValue, TValue> updateValueFactory)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IDictionary&lt;TKey, TValue&gt; | this |     |
| TKey | key | 键   |
| System.Func&lt;TKey, TValue&gt; | addValueFactory | 添加时的操作 |
| System.Func&lt;TKey, TValue, TValue&gt; | updateValueFactory | 更新时的操作 |

##### Returns

| Type | Description |
| --- | --- |
| TValue |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TKey |     |
| TValue |     |

#### AddOrUpdate&lt;TKey, TValue&gt;(IDictionary&lt;TKey, TValue&gt;, IDictionary&lt;TKey, TValue&gt;)

添加或更新键值对

##### Declaration

```
public static void AddOrUpdate<TKey, TValue>(this IDictionary<TKey, TValue> this, IDictionary<TKey, TValue> that)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IDictionary&lt;TKey, TValue&gt; | this |     |
| System.Collections.Generic.IDictionary&lt;TKey, TValue&gt; | that | 另一个字典集 |

##### Type Parameters

| Name | Description |
| --- | --- |
| TKey |     |
| TValue |     |

#### AddOrUpdate&lt;TKey, TValue&gt;(IDictionary&lt;TKey, TValue&gt;, IDictionary&lt;TKey, TValue&gt;, Func&lt;TKey, TValue, TValue&gt;)

添加或更新键值对

##### Declaration

```
public static void AddOrUpdate<TKey, TValue>(this IDictionary<TKey, TValue> this, IDictionary<TKey, TValue> that, Func<TKey, TValue, TValue> updateValueFactory)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IDictionary&lt;TKey, TValue&gt; | this |     |
| System.Collections.Generic.IDictionary&lt;TKey, TValue&gt; | that | 另一个字典集 |
| System.Func&lt;TKey, TValue, TValue&gt; | updateValueFactory | 更新时的操作 |

##### Type Parameters

| Name | Description |
| --- | --- |
| TKey |     |
| TValue |     |

#### AddOrUpdateAsync&lt;TKey, TValue&gt;(IDictionary&lt;TKey, TValue&gt;, TKey, TValue, Func&lt;TKey, TValue, Task<TValue&gt;>)

添加或更新键值对

##### Declaration

```
public static async Task<TValue> AddOrUpdateAsync<TKey, TValue>(this IDictionary<TKey, TValue> this, TKey key, TValue addValue, Func<TKey, TValue, Task<TValue>> updateValueFactory)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IDictionary&lt;TKey, TValue&gt; | this |     |
| TKey | key | 键   |
| TValue | addValue | 添加时的值 |
| System.Func&lt;TKey, TValue, System.Threading.Tasks.Task<TValue&gt;> | updateValueFactory | 更新时的操作 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;TValue&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TKey |     |
| TValue |     |

#### AddOrUpdateAsync&lt;TKey, TValue&gt;(IDictionary&lt;TKey, TValue&gt;, TKey, Func&lt;TKey, Task<TValue&gt;>, Func&lt;TKey, TValue, Task<TValue&gt;>)

添加或更新键值对

##### Declaration

```
public static async Task<TValue> AddOrUpdateAsync<TKey, TValue>(this IDictionary<TKey, TValue> this, TKey key, Func<TKey, Task<TValue>> addValueFactory, Func<TKey, TValue, Task<TValue>> updateValueFactory)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IDictionary&lt;TKey, TValue&gt; | this |     |
| TKey | key | 键   |
| System.Func&lt;TKey, System.Threading.Tasks.Task<TValue&gt;> | addValueFactory | 添加时的操作 |
| System.Func&lt;TKey, TValue, System.Threading.Tasks.Task<TValue&gt;> | updateValueFactory | 更新时的操作 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;TValue&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TKey |     |
| TValue |     |

#### AddOrUpdateAsync&lt;TKey, TValue&gt;(IDictionary&lt;TKey, TValue&gt;, IDictionary&lt;TKey, TValue&gt;, Func&lt;TKey, TValue, Task<TValue&gt;>)

添加或更新键值对

##### Declaration

```
public static Task AddOrUpdateAsync<TKey, TValue>(this IDictionary<TKey, TValue> this, IDictionary<TKey, TValue> that, Func<TKey, TValue, Task<TValue>> updateValueFactory)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IDictionary&lt;TKey, TValue&gt; | this |     |
| System.Collections.Generic.IDictionary&lt;TKey, TValue&gt; | that | 另一个字典集 |
| System.Func&lt;TKey, TValue, System.Threading.Tasks.Task<TValue&gt;> | updateValueFactory | 更新时的操作 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TKey |     |
| TValue |     |

#### AddOrUpdateAsyncTo&lt;TKey, TValue&gt;(IDictionary&lt;TKey, TValue&gt;, IDictionary&lt;TKey, TValue&gt;, Func&lt;TKey, TValue, Task<TValue&gt;>)

添加或更新键值对

##### Declaration

```
public static Task AddOrUpdateAsyncTo<TKey, TValue>(this IDictionary<TKey, TValue> this, IDictionary<TKey, TValue> that, Func<TKey, TValue, Task<TValue>> updateValueFactory)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IDictionary&lt;TKey, TValue&gt; | this |     |
| System.Collections.Generic.IDictionary&lt;TKey, TValue&gt; | that | 另一个字典集 |
| System.Func&lt;TKey, TValue, System.Threading.Tasks.Task<TValue&gt;> | updateValueFactory | 更新时的操作 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TKey |     |
| TValue |     |

#### AddOrUpdateTo&lt;TKey, TValue&gt;(IDictionary&lt;TKey, TValue&gt;, IDictionary&lt;TKey, TValue&gt;)

添加或更新键值对

##### Declaration

```
public static void AddOrUpdateTo<TKey, TValue>(this IDictionary<TKey, TValue> this, IDictionary<TKey, TValue> that)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IDictionary&lt;TKey, TValue&gt; | this |     |
| System.Collections.Generic.IDictionary&lt;TKey, TValue&gt; | that | 另一个字典集 |

##### Type Parameters

| Name | Description |
| --- | --- |
| TKey |     |
| TValue |     |

#### AddOrUpdateTo&lt;TKey, TValue&gt;(IDictionary&lt;TKey, TValue&gt;, IDictionary&lt;TKey, TValue&gt;, Func&lt;TKey, TValue, TValue&gt;)

添加或更新键值对

##### Declaration

```
public static void AddOrUpdateTo<TKey, TValue>(this IDictionary<TKey, TValue> this, IDictionary<TKey, TValue> that, Func<TKey, TValue, TValue> updateValueFactory)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IDictionary&lt;TKey, TValue&gt; | this |     |
| System.Collections.Generic.IDictionary&lt;TKey, TValue&gt; | that | 另一个字典集 |
| System.Func&lt;TKey, TValue, TValue&gt; | updateValueFactory | 更新时的操作 |

##### Type Parameters

| Name | Description |
| --- | --- |
| TKey |     |
| TValue |     |

#### AsConcurrentDictionary&lt;TKey, TValue&gt;(Dictionary&lt;TKey, TValue&gt;)

转换成并发字典集合

##### Declaration

```
public static NullableConcurrentDictionary<TKey, TValue> AsConcurrentDictionary<TKey, TValue>(this Dictionary<TKey, TValue> dic)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.Dictionary&lt;TKey, TValue&gt; | dic |     |

##### Returns

| Type | Description |
| --- | --- |
| [NullableConcurrentDictionary](CorUtils.Systems.NullableConcurrentDictionary-2.html)&lt;TKey, TValue&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TKey |     |
| TValue |     |

#### AsConcurrentDictionary&lt;TKey, TValue&gt;(Dictionary&lt;TKey, TValue&gt;, TValue)

转换成并发字典集合

##### Declaration

```
public static NullableConcurrentDictionary<TKey, TValue> AsConcurrentDictionary<TKey, TValue>(this Dictionary<TKey, TValue> dic, TValue defaultValue)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.Dictionary&lt;TKey, TValue&gt; | dic |     |
| TValue | defaultValue | 键未找到时的默认值 |

##### Returns

| Type | Description |
| --- | --- |
| [NullableConcurrentDictionary](CorUtils.Systems.NullableConcurrentDictionary-2.html)&lt;TKey, TValue&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TKey |     |
| TValue |     |

#### AsDictionary&lt;TKey, TValue&gt;(ConcurrentDictionary&lt;TKey, TValue&gt;)

转换成普通字典集合

##### Declaration

```
public static NullableDictionary<TKey, TValue> AsDictionary<TKey, TValue>(this ConcurrentDictionary<TKey, TValue> dic)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Concurrent.ConcurrentDictionary&lt;TKey, TValue&gt; | dic |     |

##### Returns

| Type | Description |
| --- | --- |
| [NullableDictionary](CorUtils.Systems.NullableDictionary-2.html)&lt;TKey, TValue&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TKey |     |
| TValue |     |

#### AsDictionary&lt;TKey, TValue&gt;(ConcurrentDictionary&lt;TKey, TValue&gt;, TValue)

转换成普通字典集合

##### Declaration

```
public static NullableDictionary<TKey, TValue> AsDictionary<TKey, TValue>(this ConcurrentDictionary<TKey, TValue> dic, TValue defaultValue)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Concurrent.ConcurrentDictionary&lt;TKey, TValue&gt; | dic |     |
| TValue | defaultValue | 键未找到时的默认值 |

##### Returns

| Type | Description |
| --- | --- |
| [NullableDictionary](CorUtils.Systems.NullableDictionary-2.html)&lt;TKey, TValue&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TKey |     |
| TValue |     |

#### ForEach&lt;TKey, TValue&gt;(IDictionary&lt;TKey, TValue&gt;, Action&lt;TKey, TValue&gt;)

遍历IEnumerable

##### Declaration

```
public static void ForEach<TKey, TValue>(this IDictionary<TKey, TValue> dic, Action<TKey, TValue> action)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IDictionary&lt;TKey, TValue&gt; | dic |     |
| System.Action&lt;TKey, TValue&gt; | action | 回调方法 |

##### Type Parameters

| Name | Description |
| --- | --- |
| TKey |     |
| TValue |     |

#### ForEachAsync&lt;TKey, TValue&gt;(IDictionary&lt;TKey, TValue&gt;, Func&lt;TKey, TValue, Task&gt;)

遍历IDictionary

##### Declaration

```
public static Task ForEachAsync<TKey, TValue>(this IDictionary<TKey, TValue> dic, Func<TKey, TValue, Task> action)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IDictionary&lt;TKey, TValue&gt; | dic |     |
| System.Func&lt;TKey, TValue, System.Threading.Tasks.Task&gt; | action | 回调方法 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TKey |     |
| TValue |     |

#### GetOrAdd&lt;TKey, TValue&gt;(IDictionary&lt;TKey, TValue&gt;, TKey, TValue)

获取或添加

##### Declaration

```
public static TValue GetOrAdd<TKey, TValue>(this IDictionary<TKey, TValue> this, TKey key, TValue addValue)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IDictionary&lt;TKey, TValue&gt; | this |     |
| TKey | key |     |
| TValue | addValue |     |

##### Returns

| Type | Description |
| --- | --- |
| TValue |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TKey |     |
| TValue |     |

#### GetOrAdd&lt;TKey, TValue&gt;(IDictionary&lt;TKey, TValue&gt;, TKey, Func&lt;TValue&gt;)

获取或添加

##### Declaration

```
public static TValue GetOrAdd<TKey, TValue>(this IDictionary<TKey, TValue> this, TKey key, Func<TValue> addValueFactory)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IDictionary&lt;TKey, TValue&gt; | this |     |
| TKey | key |     |
| System.Func&lt;TValue&gt; | addValueFactory |     |

##### Returns

| Type | Description |
| --- | --- |
| TValue |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TKey |     |
| TValue |     |

#### GetOrAddAsync&lt;TKey, TValue&gt;(IDictionary&lt;TKey, TValue&gt;, TKey, Func&lt;Task<TValue&gt;>)

获取或添加

##### Declaration

```
public static async Task<TValue> GetOrAddAsync<TKey, TValue>(this IDictionary<TKey, TValue> this, TKey key, Func<Task<TValue>> addValueFactory)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IDictionary&lt;TKey, TValue&gt; | this |     |
| TKey | key |     |
| System.Func&lt;System.Threading.Tasks.Task<TValue&gt;> | addValueFactory |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;TValue&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TKey |     |
| TValue |     |

#### ToConcurrentDictionary&lt;TSource, TKey&gt;(IEnumerable&lt;TSource&gt;, Func&lt;TSource, TKey&gt;)

安全的转换成字典集

##### Declaration

```
public static NullableConcurrentDictionary<TKey, TSource> ToConcurrentDictionary<TSource, TKey>(this IEnumerable<TSource> source, Func<TSource, TKey> keySelector)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;TSource&gt; | source |     |
| System.Func&lt;TSource, TKey&gt; | keySelector | 键选择器 |

##### Returns

| Type | Description |
| --- | --- |
| [NullableConcurrentDictionary](CorUtils.Systems.NullableConcurrentDictionary-2.html)&lt;TKey, TSource&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TSource |     |
| TKey |     |

#### ToConcurrentDictionary&lt;TSource, TKey&gt;(IEnumerable&lt;TSource&gt;, Func&lt;TSource, TKey&gt;, TSource)

安全的转换成字典集

##### Declaration

```
public static NullableConcurrentDictionary<TKey, TSource> ToConcurrentDictionary<TSource, TKey>(this IEnumerable<TSource> source, Func<TSource, TKey> keySelector, TSource defaultValue)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;TSource&gt; | source |     |
| System.Func&lt;TSource, TKey&gt; | keySelector | 键选择器 |
| TSource | defaultValue | 键未找到时的默认值 |

##### Returns

| Type | Description |
| --- | --- |
| [NullableConcurrentDictionary](CorUtils.Systems.NullableConcurrentDictionary-2.html)&lt;TKey, TSource&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TSource |     |
| TKey |     |

#### ToConcurrentDictionary&lt;TSource, TKey, TElement&gt;(IEnumerable&lt;TSource&gt;, Func&lt;TSource, TKey&gt;, Func&lt;TSource, TElement&gt;)

安全的转换成字典集

##### Declaration

```
public static NullableConcurrentDictionary<TKey, TElement> ToConcurrentDictionary<TSource, TKey, TElement>(this IEnumerable<TSource> source, Func<TSource, TKey> keySelector, Func<TSource, TElement> elementSelector)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;TSource&gt; | source |     |
| System.Func&lt;TSource, TKey&gt; | keySelector | 键选择器 |
| System.Func&lt;TSource, TElement&gt; | elementSelector | 值选择器 |

##### Returns

| Type | Description |
| --- | --- |
| [NullableConcurrentDictionary](CorUtils.Systems.NullableConcurrentDictionary-2.html)&lt;TKey, TElement&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TSource |     |
| TKey |     |
| TElement |     |

#### ToConcurrentDictionary&lt;TSource, TKey, TElement&gt;(IEnumerable&lt;TSource&gt;, Func&lt;TSource, TKey&gt;, Func&lt;TSource, TElement&gt;, TElement)

安全的转换成字典集

##### Declaration

```
public static NullableConcurrentDictionary<TKey, TElement> ToConcurrentDictionary<TSource, TKey, TElement>(this IEnumerable<TSource> source, Func<TSource, TKey> keySelector, Func<TSource, TElement> elementSelector, TElement defaultValue)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;TSource&gt; | source |     |
| System.Func&lt;TSource, TKey&gt; | keySelector | 键选择器 |
| System.Func&lt;TSource, TElement&gt; | elementSelector | 值选择器 |
| TElement | defaultValue |     |

##### Returns

| Type | Description |
| --- | --- |
| [NullableConcurrentDictionary](CorUtils.Systems.NullableConcurrentDictionary-2.html)&lt;TKey, TElement&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TSource |     |
| TKey |     |
| TElement |     |

#### ToConcurrentDictionaryAsync&lt;TSource, TKey, TElement&gt;(IEnumerable&lt;TSource&gt;, Func&lt;TSource, TKey&gt;, Func&lt;TSource, Task<TElement&gt;>)

安全的转换成字典集

##### Declaration

```
public static async Task<NullableConcurrentDictionary<TKey, TElement>> ToConcurrentDictionaryAsync<TSource, TKey, TElement>(this IEnumerable<TSource> source, Func<TSource, TKey> keySelector, Func<TSource, Task<TElement>> elementSelector)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;TSource&gt; | source |     |
| System.Func&lt;TSource, TKey&gt; | keySelector | 键选择器 |
| System.Func&lt;TSource, System.Threading.Tasks.Task<TElement&gt;> | elementSelector | 值选择器 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task<[NullableConcurrentDictionary](CorUtils.Systems.NullableConcurrentDictionary-2.html)&lt;TKey, TElement&gt;> |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TSource |     |
| TKey |     |
| TElement |     |

#### ToConcurrentDictionaryAsync&lt;TSource, TKey, TElement&gt;(IEnumerable&lt;TSource&gt;, Func&lt;TSource, TKey&gt;, Func&lt;TSource, Task<TElement&gt;>, TElement)

安全的转换成字典集

##### Declaration

```
public static async Task<NullableConcurrentDictionary<TKey, TElement>> ToConcurrentDictionaryAsync<TSource, TKey, TElement>(this IEnumerable<TSource> source, Func<TSource, TKey> keySelector, Func<TSource, Task<TElement>> elementSelector, TElement defaultValue)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;TSource&gt; | source |     |
| System.Func&lt;TSource, TKey&gt; | keySelector | 键选择器 |
| System.Func&lt;TSource, System.Threading.Tasks.Task<TElement&gt;> | elementSelector | 值选择器 |
| TElement | defaultValue | 键未找到时的默认值 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task<[NullableConcurrentDictionary](CorUtils.Systems.NullableConcurrentDictionary-2.html)&lt;TKey, TElement&gt;> |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TSource |     |
| TKey |     |
| TElement |     |

#### ToDictionarySafety&lt;TSource, TKey&gt;(IEnumerable&lt;TSource&gt;, Func&lt;TSource, TKey&gt;)

安全的转换成字典集

##### Declaration

```
public static NullableDictionary<TKey, TSource> ToDictionarySafety<TSource, TKey>(this IEnumerable<TSource> source, Func<TSource, TKey> keySelector)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;TSource&gt; | source |     |
| System.Func&lt;TSource, TKey&gt; | keySelector | 键选择器 |

##### Returns

| Type | Description |
| --- | --- |
| [NullableDictionary](CorUtils.Systems.NullableDictionary-2.html)&lt;TKey, TSource&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TSource |     |
| TKey |     |

#### ToDictionarySafety&lt;TSource, TKey&gt;(IEnumerable&lt;TSource&gt;, Func&lt;TSource, TKey&gt;, TSource)

安全的转换成字典集

##### Declaration

```
public static NullableDictionary<TKey, TSource> ToDictionarySafety<TSource, TKey>(this IEnumerable<TSource> source, Func<TSource, TKey> keySelector, TSource defaultValue)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;TSource&gt; | source |     |
| System.Func&lt;TSource, TKey&gt; | keySelector | 键选择器 |
| TSource | defaultValue | 键未找到时的默认值 |

##### Returns

| Type | Description |
| --- | --- |
| [NullableDictionary](CorUtils.Systems.NullableDictionary-2.html)&lt;TKey, TSource&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TSource |     |
| TKey |     |

#### ToDictionarySafety&lt;TSource, TKey, TElement&gt;(IEnumerable&lt;TSource&gt;, Func&lt;TSource, TKey&gt;, Func&lt;TSource, TElement&gt;)

安全的转换成字典集

##### Declaration

```
public static NullableDictionary<TKey, TElement> ToDictionarySafety<TSource, TKey, TElement>(this IEnumerable<TSource> source, Func<TSource, TKey> keySelector, Func<TSource, TElement> elementSelector)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;TSource&gt; | source |     |
| System.Func&lt;TSource, TKey&gt; | keySelector | 键选择器 |
| System.Func&lt;TSource, TElement&gt; | elementSelector | 值选择器 |

##### Returns

| Type | Description |
| --- | --- |
| [NullableDictionary](CorUtils.Systems.NullableDictionary-2.html)&lt;TKey, TElement&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TSource |     |
| TKey |     |
| TElement |     |

#### ToDictionarySafety&lt;TSource, TKey, TElement&gt;(IEnumerable&lt;TSource&gt;, Func&lt;TSource, TKey&gt;, Func&lt;TSource, TElement&gt;, TElement)

安全的转换成字典集

##### Declaration

```
public static NullableDictionary<TKey, TElement> ToDictionarySafety<TSource, TKey, TElement>(this IEnumerable<TSource> source, Func<TSource, TKey> keySelector, Func<TSource, TElement> elementSelector, TElement defaultValue)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;TSource&gt; | source |     |
| System.Func&lt;TSource, TKey&gt; | keySelector | 键选择器 |
| System.Func&lt;TSource, TElement&gt; | elementSelector | 值选择器 |
| TElement | defaultValue | 键未找到时的默认值 |

##### Returns

| Type | Description |
| --- | --- |
| [NullableDictionary](CorUtils.Systems.NullableDictionary-2.html)&lt;TKey, TElement&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TSource |     |
| TKey |     |
| TElement |     |

#### ToDictionarySafetyAsync&lt;TSource, TKey, TElement&gt;(IEnumerable&lt;TSource&gt;, Func&lt;TSource, TKey&gt;, Func&lt;TSource, Task<TElement&gt;>)

安全的转换成字典集

##### Declaration

```
public static async Task<NullableDictionary<TKey, TElement>> ToDictionarySafetyAsync<TSource, TKey, TElement>(this IEnumerable<TSource> source, Func<TSource, TKey> keySelector, Func<TSource, Task<TElement>> elementSelector)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;TSource&gt; | source |     |
| System.Func&lt;TSource, TKey&gt; | keySelector | 键选择器 |
| System.Func&lt;TSource, System.Threading.Tasks.Task<TElement&gt;> | elementSelector | 值选择器 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task<[NullableDictionary](CorUtils.Systems.NullableDictionary-2.html)&lt;TKey, TElement&gt;> |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TSource |     |
| TKey |     |
| TElement |     |

#### ToDictionarySafetyAsync&lt;TSource, TKey, TElement&gt;(IEnumerable&lt;TSource&gt;, Func&lt;TSource, TKey&gt;, Func&lt;TSource, Task<TElement&gt;>, TElement)

安全的转换成字典集

##### Declaration

```
public static async Task<NullableDictionary<TKey, TElement>> ToDictionarySafetyAsync<TSource, TKey, TElement>(this IEnumerable<TSource> source, Func<TSource, TKey> keySelector, Func<TSource, Task<TElement>> elementSelector, TElement defaultValue)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;TSource&gt; | source |     |
| System.Func&lt;TSource, TKey&gt; | keySelector | 键选择器 |
| System.Func&lt;TSource, System.Threading.Tasks.Task<TElement&gt;> | elementSelector | 值选择器 |
| TElement | defaultValue | 键未找到时的默认值 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task<[NullableDictionary](CorUtils.Systems.NullableDictionary-2.html)&lt;TKey, TElement&gt;> |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TSource |     |
| TKey |     |
| TElement |     |

#### ToDisposableConcurrentDictionary&lt;TSource, TKey&gt;(IEnumerable&lt;TSource&gt;, Func&lt;TSource, TKey&gt;)

安全的转换成字典集

##### Declaration

```
public static DisposableConcurrentDictionary<TKey, TSource> ToDisposableConcurrentDictionary<TSource, TKey>(this IEnumerable<TSource> source, Func<TSource, TKey> keySelector)
    where TSource : IDisposable
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;TSource&gt; | source |     |
| System.Func&lt;TSource, TKey&gt; | keySelector | 键选择器 |

##### Returns

| Type | Description |
| --- | --- |
| [DisposableConcurrentDictionary](CorUtils.Systems.DisposableConcurrentDictionary-2.html)&lt;TKey, TSource&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TSource |     |
| TKey |     |

#### ToDisposableConcurrentDictionary&lt;TSource, TKey&gt;(IEnumerable&lt;TSource&gt;, Func&lt;TSource, TKey&gt;, TSource)

安全的转换成字典集

##### Declaration

```
public static DisposableConcurrentDictionary<TKey, TSource> ToDisposableConcurrentDictionary<TSource, TKey>(this IEnumerable<TSource> source, Func<TSource, TKey> keySelector, TSource defaultValue)
    where TSource : IDisposable
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;TSource&gt; | source |     |
| System.Func&lt;TSource, TKey&gt; | keySelector | 键选择器 |
| TSource | defaultValue | 键未找到时的默认值 |

##### Returns

| Type | Description |
| --- | --- |
| [DisposableConcurrentDictionary](CorUtils.Systems.DisposableConcurrentDictionary-2.html)&lt;TKey, TSource&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TSource |     |
| TKey |     |

#### ToDisposableConcurrentDictionary&lt;TSource, TKey, TElement&gt;(IEnumerable&lt;TSource&gt;, Func&lt;TSource, TKey&gt;, Func&lt;TSource, TElement&gt;)

安全的转换成字典集

##### Declaration

```
public static DisposableConcurrentDictionary<TKey, TElement> ToDisposableConcurrentDictionary<TSource, TKey, TElement>(this IEnumerable<TSource> source, Func<TSource, TKey> keySelector, Func<TSource, TElement> elementSelector)
    where TElement : IDisposable
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;TSource&gt; | source |     |
| System.Func&lt;TSource, TKey&gt; | keySelector | 键选择器 |
| System.Func&lt;TSource, TElement&gt; | elementSelector | 值选择器 |

##### Returns

| Type | Description |
| --- | --- |
| [DisposableConcurrentDictionary](CorUtils.Systems.DisposableConcurrentDictionary-2.html)&lt;TKey, TElement&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TSource |     |
| TKey |     |
| TElement |     |

#### ToDisposableConcurrentDictionary&lt;TSource, TKey, TElement&gt;(IEnumerable&lt;TSource&gt;, Func&lt;TSource, TKey&gt;, Func&lt;TSource, TElement&gt;, TElement)

安全的转换成字典集

##### Declaration

```
public static DisposableConcurrentDictionary<TKey, TElement> ToDisposableConcurrentDictionary<TSource, TKey, TElement>(this IEnumerable<TSource> source, Func<TSource, TKey> keySelector, Func<TSource, TElement> elementSelector, TElement defaultValue)
    where TElement : IDisposable
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;TSource&gt; | source |     |
| System.Func&lt;TSource, TKey&gt; | keySelector | 键选择器 |
| System.Func&lt;TSource, TElement&gt; | elementSelector | 值选择器 |
| TElement | defaultValue |     |

##### Returns

| Type | Description |
| --- | --- |
| [DisposableConcurrentDictionary](CorUtils.Systems.DisposableConcurrentDictionary-2.html)&lt;TKey, TElement&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TSource |     |
| TKey |     |
| TElement |     |

#### ToDisposableConcurrentDictionaryAsync&lt;TSource, TKey, TElement&gt;(IEnumerable&lt;TSource&gt;, Func&lt;TSource, TKey&gt;, Func&lt;TSource, Task<TElement&gt;>)

安全的转换成字典集

##### Declaration

```
public static async Task<DisposableConcurrentDictionary<TKey, TElement>> ToDisposableConcurrentDictionaryAsync<TSource, TKey, TElement>(this IEnumerable<TSource> source, Func<TSource, TKey> keySelector, Func<TSource, Task<TElement>> elementSelector)
    where TElement : IDisposable
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;TSource&gt; | source |     |
| System.Func&lt;TSource, TKey&gt; | keySelector | 键选择器 |
| System.Func&lt;TSource, System.Threading.Tasks.Task<TElement&gt;> | elementSelector | 值选择器 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task<[DisposableConcurrentDictionary](CorUtils.Systems.DisposableConcurrentDictionary-2.html)&lt;TKey, TElement&gt;> |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TSource |     |
| TKey |     |
| TElement |     |

#### ToDisposableConcurrentDictionaryAsync&lt;TSource, TKey, TElement&gt;(IEnumerable&lt;TSource&gt;, Func&lt;TSource, TKey&gt;, Func&lt;TSource, Task<TElement&gt;>, TElement)

安全的转换成字典集

##### Declaration

```
public static async Task<DisposableConcurrentDictionary<TKey, TElement>> ToDisposableConcurrentDictionaryAsync<TSource, TKey, TElement>(this IEnumerable<TSource> source, Func<TSource, TKey> keySelector, Func<TSource, Task<TElement>> elementSelector, TElement defaultValue)
    where TElement : IDisposable
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;TSource&gt; | source |     |
| System.Func&lt;TSource, TKey&gt; | keySelector | 键选择器 |
| System.Func&lt;TSource, System.Threading.Tasks.Task<TElement&gt;> | elementSelector | 值选择器 |
| TElement | defaultValue | 键未找到时的默认值 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task<[DisposableConcurrentDictionary](CorUtils.Systems.DisposableConcurrentDictionary-2.html)&lt;TKey, TElement&gt;> |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TSource |     |
| TKey |     |
| TElement |     |

#### ToDisposableDictionarySafety&lt;TSource, TKey&gt;(IEnumerable&lt;TSource&gt;, Func&lt;TSource, TKey&gt;)

安全的转换成字典集

##### Declaration

```
public static DisposableDictionary<TKey, TSource> ToDisposableDictionarySafety<TSource, TKey>(this IEnumerable<TSource> source, Func<TSource, TKey> keySelector)
    where TSource : IDisposable
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;TSource&gt; | source |     |
| System.Func&lt;TSource, TKey&gt; | keySelector | 键选择器 |

##### Returns

| Type | Description |
| --- | --- |
| [DisposableDictionary](CorUtils.Systems.DisposableDictionary-2.html)&lt;TKey, TSource&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TSource |     |
| TKey |     |

#### ToDisposableDictionarySafety&lt;TSource, TKey&gt;(IEnumerable&lt;TSource&gt;, Func&lt;TSource, TKey&gt;, TSource)

安全的转换成字典集

##### Declaration

```
public static DisposableDictionary<TKey, TSource> ToDisposableDictionarySafety<TSource, TKey>(this IEnumerable<TSource> source, Func<TSource, TKey> keySelector, TSource defaultValue)
    where TSource : IDisposable
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;TSource&gt; | source |     |
| System.Func&lt;TSource, TKey&gt; | keySelector | 键选择器 |
| TSource | defaultValue | 键未找到时的默认值 |

##### Returns

| Type | Description |
| --- | --- |
| [DisposableDictionary](CorUtils.Systems.DisposableDictionary-2.html)&lt;TKey, TSource&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TSource |     |
| TKey |     |

#### ToDisposableDictionarySafety&lt;TSource, TKey, TElement&gt;(IEnumerable&lt;TSource&gt;, Func&lt;TSource, TKey&gt;, Func&lt;TSource, TElement&gt;)

安全的转换成字典集

##### Declaration

```
public static DisposableDictionary<TKey, TElement> ToDisposableDictionarySafety<TSource, TKey, TElement>(this IEnumerable<TSource> source, Func<TSource, TKey> keySelector, Func<TSource, TElement> elementSelector)
    where TElement : IDisposable
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;TSource&gt; | source |     |
| System.Func&lt;TSource, TKey&gt; | keySelector | 键选择器 |
| System.Func&lt;TSource, TElement&gt; | elementSelector | 值选择器 |

##### Returns

| Type | Description |
| --- | --- |
| [DisposableDictionary](CorUtils.Systems.DisposableDictionary-2.html)&lt;TKey, TElement&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TSource |     |
| TKey |     |
| TElement |     |

#### ToDisposableDictionarySafety&lt;TSource, TKey, TElement&gt;(IEnumerable&lt;TSource&gt;, Func&lt;TSource, TKey&gt;, Func&lt;TSource, TElement&gt;, TElement)

安全的转换成字典集

##### Declaration

```
public static DisposableDictionary<TKey, TElement> ToDisposableDictionarySafety<TSource, TKey, TElement>(this IEnumerable<TSource> source, Func<TSource, TKey> keySelector, Func<TSource, TElement> elementSelector, TElement defaultValue)
    where TElement : IDisposable
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;TSource&gt; | source |     |
| System.Func&lt;TSource, TKey&gt; | keySelector | 键选择器 |
| System.Func&lt;TSource, TElement&gt; | elementSelector | 值选择器 |
| TElement | defaultValue | 键未找到时的默认值 |

##### Returns

| Type | Description |
| --- | --- |
| [DisposableDictionary](CorUtils.Systems.DisposableDictionary-2.html)&lt;TKey, TElement&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TSource |     |
| TKey |     |
| TElement |     |

#### ToDisposableDictionarySafetyAsync&lt;TSource, TKey, TElement&gt;(IEnumerable&lt;TSource&gt;, Func&lt;TSource, TKey&gt;, Func&lt;TSource, Task<TElement&gt;>)

安全的转换成字典集

##### Declaration

```
public static async Task<DisposableDictionary<TKey, TElement>> ToDisposableDictionarySafetyAsync<TSource, TKey, TElement>(this IEnumerable<TSource> source, Func<TSource, TKey> keySelector, Func<TSource, Task<TElement>> elementSelector)
    where TElement : IDisposable
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;TSource&gt; | source |     |
| System.Func&lt;TSource, TKey&gt; | keySelector | 键选择器 |
| System.Func&lt;TSource, System.Threading.Tasks.Task<TElement&gt;> | elementSelector | 值选择器 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task<[DisposableDictionary](CorUtils.Systems.DisposableDictionary-2.html)&lt;TKey, TElement&gt;> |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TSource |     |
| TKey |     |
| TElement |     |

#### ToDisposableDictionarySafetyAsync&lt;TSource, TKey, TElement&gt;(IEnumerable&lt;TSource&gt;, Func&lt;TSource, TKey&gt;, Func&lt;TSource, Task<TElement&gt;>, TElement)

安全的转换成字典集

##### Declaration

```
public static async Task<DisposableDictionary<TKey, TElement>> ToDisposableDictionarySafetyAsync<TSource, TKey, TElement>(this IEnumerable<TSource> source, Func<TSource, TKey> keySelector, Func<TSource, Task<TElement>> elementSelector, TElement defaultValue)
    where TElement : IDisposable
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;TSource&gt; | source |     |
| System.Func&lt;TSource, TKey&gt; | keySelector | 键选择器 |
| System.Func&lt;TSource, System.Threading.Tasks.Task<TElement&gt;> | elementSelector | 值选择器 |
| TElement | defaultValue | 键未找到时的默认值 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task<[DisposableDictionary](CorUtils.Systems.DisposableDictionary-2.html)&lt;TKey, TElement&gt;> |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TSource |     |
| TKey |     |
| TElement |     |

- 

##### In This Article

[Back to top](#top) Generated by **DocFX**