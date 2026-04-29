# CorUtils.Systems.NullableConcurrentDictionary-2

﻿

Toggle navigation

![](../logo.svg)

- 

[Show / Hide Table of Contents](#sidetoggle)

# Class NullableConcurrentDictionary&lt;TKey, TValue&gt;

支持null-key和value的字典类型

##### Inheritance

System.Object

System.Collections.Concurrent.ConcurrentDictionary<[NullObject](CorUtils.Systems.NullObject-1.html)&lt;TKey&gt;, TValue>

NullableConcurrentDictionary&lt;TKey, TValue&gt;

[DisposableConcurrentDictionary&lt;TKey, TValue&gt;](CorUtils.Systems.DisposableConcurrentDictionary-2.html)

##### Implements

System.Collections.Generic.IDictionary<[NullObject](CorUtils.Systems.NullObject-1.html)&lt;TKey&gt;, TValue>

System.Collections.Generic.ICollection<System.Collections.Generic.KeyValuePair<[NullObject](CorUtils.Systems.NullObject-1.html)&lt;TKey&gt;, TValue>>

System.Collections.Generic.IReadOnlyDictionary<[NullObject](CorUtils.Systems.NullObject-1.html)&lt;TKey&gt;, TValue>

System.Collections.Generic.IReadOnlyCollection<System.Collections.Generic.KeyValuePair<[NullObject](CorUtils.Systems.NullObject-1.html)&lt;TKey&gt;, TValue>>

System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<[NullObject](CorUtils.Systems.NullObject-1.html)&lt;TKey&gt;, TValue>>

System.Collections.IDictionary

System.Collections.ICollection

System.Collections.IEnumerable

##### Inherited Members

System.Collections.Concurrent.ConcurrentDictionary&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>.System.Collections.IDictionary.get_Item(System.Object)

System.Collections.Concurrent.ConcurrentDictionary&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>.System.Collections.IDictionary.set_Item(System.Object, System.Object)

System.Collections.Concurrent.ConcurrentDictionary&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>.AddOrUpdate(CorUtils.Systems.NullObject&lt;TKey&gt;, System.Func&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>, System.Func&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue, TValue>)

System.Collections.Concurrent.ConcurrentDictionary&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>.AddOrUpdate(CorUtils.Systems.NullObject&lt;TKey&gt;, TValue, System.Func&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue, TValue>)

System.Collections.Concurrent.ConcurrentDictionary&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>.AddOrUpdate&lt;TArg&gt;(CorUtils.Systems.NullObject&lt;TKey&gt;, System.Func&lt;CorUtils.Systems.NullObject<TKey&gt;, TArg, TValue>, System.Func&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue, TArg, TValue>, TArg)

System.Collections.Concurrent.ConcurrentDictionary&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>.Clear()

System.Collections.Concurrent.ConcurrentDictionary&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>.ContainsKey(CorUtils.Systems.NullObject&lt;TKey&gt;)

System.Collections.Concurrent.ConcurrentDictionary&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>.GetEnumerator()

System.Collections.Concurrent.ConcurrentDictionary&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>.GetOrAdd(CorUtils.Systems.NullObject&lt;TKey&gt;, System.Func&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>)

System.Collections.Concurrent.ConcurrentDictionary&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>.GetOrAdd(CorUtils.Systems.NullObject&lt;TKey&gt;, TValue)

System.Collections.Concurrent.ConcurrentDictionary&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>.GetOrAdd&lt;TArg&gt;(CorUtils.Systems.NullObject&lt;TKey&gt;, System.Func&lt;CorUtils.Systems.NullObject<TKey&gt;, TArg, TValue>, TArg)

System.Collections.Concurrent.ConcurrentDictionary&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>.System.Collections.Generic.ICollection&lt;System.Collections.Generic.KeyValuePair<CorUtils.Systems.NullObject<TKey&gt;, TValue>>.Add(System.Collections.Generic.KeyValuePair&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>)

System.Collections.Concurrent.ConcurrentDictionary&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>.System.Collections.Generic.ICollection&lt;System.Collections.Generic.KeyValuePair<CorUtils.Systems.NullObject<TKey&gt;, TValue>>.Contains(System.Collections.Generic.KeyValuePair&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>)

System.Collections.Concurrent.ConcurrentDictionary&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>.System.Collections.Generic.ICollection&lt;System.Collections.Generic.KeyValuePair<CorUtils.Systems.NullObject<TKey&gt;, TValue>>.CopyTo(System.Collections.Generic.KeyValuePair&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>\[\], System.Int32)

System.Collections.Concurrent.ConcurrentDictionary&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>.System.Collections.Generic.ICollection&lt;System.Collections.Generic.KeyValuePair<CorUtils.Systems.NullObject<TKey&gt;, TValue>>.Remove(System.Collections.Generic.KeyValuePair&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>)

System.Collections.Concurrent.ConcurrentDictionary&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>.System.Collections.Generic.IDictionary&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>.Add(CorUtils.Systems.NullObject&lt;TKey&gt;, TValue)

System.Collections.Concurrent.ConcurrentDictionary&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>.System.Collections.Generic.IDictionary&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>.Remove(CorUtils.Systems.NullObject&lt;TKey&gt;)

System.Collections.Concurrent.ConcurrentDictionary&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>.System.Collections.ICollection.CopyTo(System.Array, System.Int32)

System.Collections.Concurrent.ConcurrentDictionary&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>.System.Collections.IDictionary.Add(System.Object, System.Object)

System.Collections.Concurrent.ConcurrentDictionary&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>.System.Collections.IDictionary.Contains(System.Object)

System.Collections.Concurrent.ConcurrentDictionary&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>.System.Collections.IDictionary.GetEnumerator()

System.Collections.Concurrent.ConcurrentDictionary&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>.System.Collections.IDictionary.Remove(System.Object)

System.Collections.Concurrent.ConcurrentDictionary&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>.System.Collections.IEnumerable.GetEnumerator()

System.Collections.Concurrent.ConcurrentDictionary&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>.ToArray()

System.Collections.Concurrent.ConcurrentDictionary&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>.TryAdd(CorUtils.Systems.NullObject&lt;TKey&gt;, TValue)

System.Collections.Concurrent.ConcurrentDictionary&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>.TryGetValue(CorUtils.Systems.NullObject&lt;TKey&gt;, TValue)

System.Collections.Concurrent.ConcurrentDictionary&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>.TryRemove(System.Collections.Generic.KeyValuePair&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>)

System.Collections.Concurrent.ConcurrentDictionary&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>.TryRemove(CorUtils.Systems.NullObject&lt;TKey&gt;, TValue)

System.Collections.Concurrent.ConcurrentDictionary&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>.TryUpdate(CorUtils.Systems.NullObject&lt;TKey&gt;, TValue, TValue)

System.Collections.Concurrent.ConcurrentDictionary&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>.Comparer

System.Collections.Concurrent.ConcurrentDictionary&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>.Count

System.Collections.Concurrent.ConcurrentDictionary&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>.IsEmpty

System.Collections.Concurrent.ConcurrentDictionary&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>.Item\[CorUtils.Systems.NullObject&lt;TKey&gt;\]

System.Collections.Concurrent.ConcurrentDictionary&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>.Keys

System.Collections.Concurrent.ConcurrentDictionary&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>.System.Collections.Generic.ICollection&lt;System.Collections.Generic.KeyValuePair<CorUtils.Systems.NullObject<TKey&gt;, TValue>>.IsReadOnly

System.Collections.Concurrent.ConcurrentDictionary&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>.System.Collections.Generic.IReadOnlyDictionary&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>.Keys

System.Collections.Concurrent.ConcurrentDictionary&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>.System.Collections.Generic.IReadOnlyDictionary&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>.Values

System.Collections.Concurrent.ConcurrentDictionary&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>.System.Collections.ICollection.IsSynchronized

System.Collections.Concurrent.ConcurrentDictionary&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>.System.Collections.ICollection.SyncRoot

System.Collections.Concurrent.ConcurrentDictionary&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>.System.Collections.IDictionary.IsFixedSize

System.Collections.Concurrent.ConcurrentDictionary&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>.System.Collections.IDictionary.IsReadOnly

System.Collections.Concurrent.ConcurrentDictionary&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>.System.Collections.IDictionary.Item\[System.Object\]

System.Collections.Concurrent.ConcurrentDictionary&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>.System.Collections.IDictionary.Keys

System.Collections.Concurrent.ConcurrentDictionary&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>.System.Collections.IDictionary.Values

System.Collections.Concurrent.ConcurrentDictionary&lt;CorUtils.Systems.NullObject<TKey&gt;, TValue>.Values

System.Object.Equals(System.Object)

System.Object.Equals(System.Object, System.Object)

System.Object.GetHashCode()

System.Object.GetType()

System.Object.MemberwiseClone()

System.Object.ReferenceEquals(System.Object, System.Object)

System.Object.ToString()

###### **Namespace**: [CorUtils.Systems](CorUtils.Systems.html)

###### **Assembly**: CorUtils.dll

##### Syntax

```
public class NullableConcurrentDictionary<TKey, TValue> : ConcurrentDictionary<NullObject<TKey>, TValue>, IDictionary<NullObject<TKey>, TValue>, ICollection<KeyValuePair<NullObject<TKey>, TValue>>, IReadOnlyDictionary<NullObject<TKey>, TValue>, IReadOnlyCollection<KeyValuePair<NullObject<TKey>, TValue>>, IEnumerable<KeyValuePair<NullObject<TKey>, TValue>>, IDictionary, ICollection, IEnumerable
```

##### Type Parameters

| Name | Description |
| --- | --- |
| TKey |     |
| TValue |     |

### Constructors

#### NullableConcurrentDictionary()

##### Declaration

```
public NullableConcurrentDictionary()
```

#### NullableConcurrentDictionary(TValue)

##### Declaration

```
public NullableConcurrentDictionary(TValue fallbackValue)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| TValue | fallbackValue |     |

#### NullableConcurrentDictionary(IEqualityComparer&lt;NullObject<TKey&gt;>)

##### Declaration

```
public NullableConcurrentDictionary(IEqualityComparer<NullObject<TKey>> comparer)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEqualityComparer<[NullObject](CorUtils.Systems.NullObject-1.html)&lt;TKey&gt;> | comparer |     |

#### NullableConcurrentDictionary(Int32, Int32)

##### Declaration

```
public NullableConcurrentDictionary(int concurrencyLevel, int capacity)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Int32 | concurrencyLevel |     |
| System.Int32 | capacity |     |

### Properties

#### Item\[NullObject&lt;TKey&gt;\]

##### Declaration

```
public TValue this[NullObject<TKey> key] { get; set; }
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| [NullObject](CorUtils.Systems.NullObject-1.html)&lt;TKey&gt; | key |     |

##### Property Value

| Type | Description |
| --- | --- |
| TValue |     |

### Operators

#### Implicit(NullableConcurrentDictionary&lt;TKey, TValue&gt; to ConcurrentDictionary&lt;TKey, TValue&gt;)

隐式转换

##### Declaration

```
public static implicit operator ConcurrentDictionary<TKey, TValue>(NullableConcurrentDictionary<TKey, TValue> dic)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| [NullableConcurrentDictionary](CorUtils.Systems.NullableConcurrentDictionary-2.html)&lt;TKey, TValue&gt; | dic |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Collections.Concurrent.ConcurrentDictionary&lt;TKey, TValue&gt; |     |

#### Implicit(ConcurrentDictionary&lt;TKey, TValue&gt; to NullableConcurrentDictionary&lt;TKey, TValue&gt;)

隐式转换

##### Declaration

```
public static implicit operator NullableConcurrentDictionary<TKey, TValue>(ConcurrentDictionary<TKey, TValue> dic)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Concurrent.ConcurrentDictionary&lt;TKey, TValue&gt; | dic |     |

##### Returns

| Type | Description |
| --- | --- |
| [NullableConcurrentDictionary](CorUtils.Systems.NullableConcurrentDictionary-2.html)&lt;TKey, TValue&gt; |     |

#### Implicit(Dictionary&lt;TKey, TValue&gt; to NullableConcurrentDictionary&lt;TKey, TValue&gt;)

隐式转换

##### Declaration

```
public static implicit operator NullableConcurrentDictionary<TKey, TValue>(Dictionary<TKey, TValue> dic)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.Dictionary&lt;TKey, TValue&gt; | dic |     |

##### Returns

| Type | Description |
| --- | --- |
| [NullableConcurrentDictionary](CorUtils.Systems.NullableConcurrentDictionary-2.html)&lt;TKey, TValue&gt; |     |

### Implements

System.Collections.Generic.IDictionary&lt;TKey, TValue&gt;

System.Collections.Generic.ICollection&lt;T&gt;

System.Collections.Generic.IReadOnlyDictionary&lt;TKey, TValue&gt;

System.Collections.Generic.IReadOnlyCollection&lt;T&gt;

System.Collections.Generic.IEnumerable&lt;T&gt;

System.Collections.IDictionary

System.Collections.ICollection

System.Collections.IEnumerable

### Extension Methods

[IDictionaryExtensions.AddOrUpdate&lt;TKey, TValue&gt;(IDictionary&lt;TKey, TValue&gt;, IDictionary&lt;TKey, TValue&gt;)](CorUtils.IDictionaryExtensions.html#CorUtils_IDictionaryExtensions_AddOrUpdate__2_System_Collections_Generic_IDictionary___0___1__System_Collections_Generic_IDictionary___0___1__)

[IDictionaryExtensions.AddOrUpdate&lt;TKey, TValue&gt;(NullableConcurrentDictionary&lt;TKey, TValue&gt;, IDictionary&lt;TKey, TValue&gt;)](CorUtils.IDictionaryExtensions.html#CorUtils_IDictionaryExtensions_AddOrUpdate__2_CorUtils_Systems_NullableConcurrentDictionary___0___1__System_Collections_Generic_IDictionary___0___1__)

[IDictionaryExtensions.AddOrUpdateTo&lt;TKey, TValue&gt;(IDictionary&lt;TKey, TValue&gt;, IDictionary&lt;TKey, TValue&gt;)](CorUtils.IDictionaryExtensions.html#CorUtils_IDictionaryExtensions_AddOrUpdateTo__2_System_Collections_Generic_IDictionary___0___1__System_Collections_Generic_IDictionary___0___1__)

[IDictionaryExtensions.AddOrUpdate&lt;TKey, TValue&gt;(IDictionary&lt;TKey, TValue&gt;, TKey, TValue, Func&lt;TKey, TValue, TValue&gt;)](CorUtils.IDictionaryExtensions.html#CorUtils_IDictionaryExtensions_AddOrUpdate__2_System_Collections_Generic_IDictionary___0___1____0___1_System_Func___0___1___1__)

[IDictionaryExtensions.AddOrUpdateAsync&lt;TKey, TValue&gt;(IDictionary&lt;TKey, TValue&gt;, TKey, TValue, Func&lt;TKey, TValue, Task<TValue&gt;>)](CorUtils.IDictionaryExtensions.html#CorUtils_IDictionaryExtensions_AddOrUpdateAsync__2_System_Collections_Generic_IDictionary___0___1____0___1_System_Func___0___1_System_Threading_Tasks_Task___1___)

[IDictionaryExtensions.AddOrUpdate&lt;TKey, TValue&gt;(IDictionary&lt;TKey, TValue&gt;, TKey, TValue, TValue)](CorUtils.IDictionaryExtensions.html#CorUtils_IDictionaryExtensions_AddOrUpdate__2_System_Collections_Generic_IDictionary___0___1____0___1___1_)

[IDictionaryExtensions.AddOrUpdate&lt;TKey, TValue&gt;(IDictionary&lt;TKey, TValue&gt;, IDictionary&lt;TKey, TValue&gt;, Func&lt;TKey, TValue, TValue&gt;)](CorUtils.IDictionaryExtensions.html#CorUtils_IDictionaryExtensions_AddOrUpdate__2_System_Collections_Generic_IDictionary___0___1__System_Collections_Generic_IDictionary___0___1__System_Func___0___1___1__)

[IDictionaryExtensions.AddOrUpdateAsync&lt;TKey, TValue&gt;(IDictionary&lt;TKey, TValue&gt;, IDictionary&lt;TKey, TValue&gt;, Func&lt;TKey, TValue, Task<TValue&gt;>)](CorUtils.IDictionaryExtensions.html#CorUtils_IDictionaryExtensions_AddOrUpdateAsync__2_System_Collections_Generic_IDictionary___0___1__System_Collections_Generic_IDictionary___0___1__System_Func___0___1_System_Threading_Tasks_Task___1___)

[IDictionaryExtensions.AddOrUpdateTo&lt;TKey, TValue&gt;(IDictionary&lt;TKey, TValue&gt;, IDictionary&lt;TKey, TValue&gt;, Func&lt;TKey, TValue, TValue&gt;)](CorUtils.IDictionaryExtensions.html#CorUtils_IDictionaryExtensions_AddOrUpdateTo__2_System_Collections_Generic_IDictionary___0___1__System_Collections_Generic_IDictionary___0___1__System_Func___0___1___1__)

[IDictionaryExtensions.AddOrUpdateAsyncTo&lt;TKey, TValue&gt;(IDictionary&lt;TKey, TValue&gt;, IDictionary&lt;TKey, TValue&gt;, Func&lt;TKey, TValue, Task<TValue&gt;>)](CorUtils.IDictionaryExtensions.html#CorUtils_IDictionaryExtensions_AddOrUpdateAsyncTo__2_System_Collections_Generic_IDictionary___0___1__System_Collections_Generic_IDictionary___0___1__System_Func___0___1_System_Threading_Tasks_Task___1___)

[IDictionaryExtensions.AddOrUpdate&lt;TKey, TValue&gt;(IDictionary&lt;TKey, TValue&gt;, TKey, Func&lt;TKey, TValue&gt;, Func&lt;TKey, TValue, TValue&gt;)](CorUtils.IDictionaryExtensions.html#CorUtils_IDictionaryExtensions_AddOrUpdate__2_System_Collections_Generic_IDictionary___0___1____0_System_Func___0___1__System_Func___0___1___1__)

[IDictionaryExtensions.AddOrUpdateAsync&lt;TKey, TValue&gt;(IDictionary&lt;TKey, TValue&gt;, TKey, Func&lt;TKey, Task<TValue&gt;>, Func&lt;TKey, TValue, Task<TValue&gt;>)](CorUtils.IDictionaryExtensions.html#CorUtils_IDictionaryExtensions_AddOrUpdateAsync__2_System_Collections_Generic_IDictionary___0___1____0_System_Func___0_System_Threading_Tasks_Task___1___System_Func___0___1_System_Threading_Tasks_Task___1___)

[IDictionaryExtensions.GetOrAdd&lt;TKey, TValue&gt;(IDictionary&lt;TKey, TValue&gt;, TKey, Func&lt;TValue&gt;)](CorUtils.IDictionaryExtensions.html#CorUtils_IDictionaryExtensions_GetOrAdd__2_System_Collections_Generic_IDictionary___0___1____0_System_Func___1__)

[IDictionaryExtensions.GetOrAddAsync&lt;TKey, TValue&gt;(IDictionary&lt;TKey, TValue&gt;, TKey, Func&lt;Task<TValue&gt;>)](CorUtils.IDictionaryExtensions.html#CorUtils_IDictionaryExtensions_GetOrAddAsync__2_System_Collections_Generic_IDictionary___0___1____0_System_Func_System_Threading_Tasks_Task___1___)

[IDictionaryExtensions.GetOrAdd&lt;TKey, TValue&gt;(IDictionary&lt;TKey, TValue&gt;, TKey, TValue)](CorUtils.IDictionaryExtensions.html#CorUtils_IDictionaryExtensions_GetOrAdd__2_System_Collections_Generic_IDictionary___0___1____0___1_)

[IDictionaryExtensions.ForEach&lt;TKey, TValue&gt;(IDictionary&lt;TKey, TValue&gt;, Action&lt;TKey, TValue&gt;)](CorUtils.IDictionaryExtensions.html#CorUtils_IDictionaryExtensions_ForEach__2_System_Collections_Generic_IDictionary___0___1__System_Action___0___1__)

[IDictionaryExtensions.ForEachAsync&lt;TKey, TValue&gt;(IDictionary&lt;TKey, TValue&gt;, Func&lt;TKey, TValue, Task&gt;)](CorUtils.IDictionaryExtensions.html#CorUtils_IDictionaryExtensions_ForEachAsync__2_System_Collections_Generic_IDictionary___0___1__System_Func___0___1_System_Threading_Tasks_Task__)

[IDictionaryExtensions.ToDictionarySafety&lt;TSource, TKey&gt;(IEnumerable&lt;TSource&gt;, Func&lt;TSource, TKey&gt;)](CorUtils.IDictionaryExtensions.html#CorUtils_IDictionaryExtensions_ToDictionarySafety__2_System_Collections_Generic_IEnumerable___0__System_Func___0___1__)

[IDictionaryExtensions.ToDictionarySafety&lt;TSource, TKey&gt;(IEnumerable&lt;TSource&gt;, Func&lt;TSource, TKey&gt;, TSource)](CorUtils.IDictionaryExtensions.html#CorUtils_IDictionaryExtensions_ToDictionarySafety__2_System_Collections_Generic_IEnumerable___0__System_Func___0___1____0_)

[IDictionaryExtensions.ToDictionarySafety&lt;TSource, TKey, TElement&gt;(IEnumerable&lt;TSource&gt;, Func&lt;TSource, TKey&gt;, Func&lt;TSource, TElement&gt;)](CorUtils.IDictionaryExtensions.html#CorUtils_IDictionaryExtensions_ToDictionarySafety__3_System_Collections_Generic_IEnumerable___0__System_Func___0___1__System_Func___0___2__)

[IDictionaryExtensions.ToDictionarySafety&lt;TSource, TKey, TElement&gt;(IEnumerable&lt;TSource&gt;, Func&lt;TSource, TKey&gt;, Func&lt;TSource, TElement&gt;, TElement)](CorUtils.IDictionaryExtensions.html#CorUtils_IDictionaryExtensions_ToDictionarySafety__3_System_Collections_Generic_IEnumerable___0__System_Func___0___1__System_Func___0___2____2_)

[IDictionaryExtensions.ToDictionarySafetyAsync&lt;TSource, TKey, TElement&gt;(IEnumerable&lt;TSource&gt;, Func&lt;TSource, TKey&gt;, Func&lt;TSource, Task<TElement&gt;>)](CorUtils.IDictionaryExtensions.html#CorUtils_IDictionaryExtensions_ToDictionarySafetyAsync__3_System_Collections_Generic_IEnumerable___0__System_Func___0___1__System_Func___0_System_Threading_Tasks_Task___2___)

[IDictionaryExtensions.ToDictionarySafetyAsync&lt;TSource, TKey, TElement&gt;(IEnumerable&lt;TSource&gt;, Func&lt;TSource, TKey&gt;, Func&lt;TSource, Task<TElement&gt;>, TElement)](CorUtils.IDictionaryExtensions.html#CorUtils_IDictionaryExtensions_ToDictionarySafetyAsync__3_System_Collections_Generic_IEnumerable___0__System_Func___0___1__System_Func___0_System_Threading_Tasks_Task___2_____2_)

[IDictionaryExtensions.ToDisposableDictionarySafety&lt;TSource, TKey, TElement&gt;(IEnumerable&lt;TSource&gt;, Func&lt;TSource, TKey&gt;, Func&lt;TSource, TElement&gt;)](CorUtils.IDictionaryExtensions.html#CorUtils_IDictionaryExtensions_ToDisposableDictionarySafety__3_System_Collections_Generic_IEnumerable___0__System_Func___0___1__System_Func___0___2__)

[IDictionaryExtensions.ToDisposableDictionarySafety&lt;TSource, TKey, TElement&gt;(IEnumerable&lt;TSource&gt;, Func&lt;TSource, TKey&gt;, Func&lt;TSource, TElement&gt;, TElement)](CorUtils.IDictionaryExtensions.html#CorUtils_IDictionaryExtensions_ToDisposableDictionarySafety__3_System_Collections_Generic_IEnumerable___0__System_Func___0___1__System_Func___0___2____2_)

[IDictionaryExtensions.ToDisposableDictionarySafetyAsync&lt;TSource, TKey, TElement&gt;(IEnumerable&lt;TSource&gt;, Func&lt;TSource, TKey&gt;, Func&lt;TSource, Task<TElement&gt;>)](CorUtils.IDictionaryExtensions.html#CorUtils_IDictionaryExtensions_ToDisposableDictionarySafetyAsync__3_System_Collections_Generic_IEnumerable___0__System_Func___0___1__System_Func___0_System_Threading_Tasks_Task___2___)

[IDictionaryExtensions.ToDisposableDictionarySafetyAsync&lt;TSource, TKey, TElement&gt;(IEnumerable&lt;TSource&gt;, Func&lt;TSource, TKey&gt;, Func&lt;TSource, Task<TElement&gt;>, TElement)](CorUtils.IDictionaryExtensions.html#CorUtils_IDictionaryExtensions_ToDisposableDictionarySafetyAsync__3_System_Collections_Generic_IEnumerable___0__System_Func___0___1__System_Func___0_System_Threading_Tasks_Task___2_____2_)

[IDictionaryExtensions.ToConcurrentDictionary&lt;TSource, TKey&gt;(IEnumerable&lt;TSource&gt;, Func&lt;TSource, TKey&gt;)](CorUtils.IDictionaryExtensions.html#CorUtils_IDictionaryExtensions_ToConcurrentDictionary__2_System_Collections_Generic_IEnumerable___0__System_Func___0___1__)

[IDictionaryExtensions.ToConcurrentDictionary&lt;TSource, TKey&gt;(IEnumerable&lt;TSource&gt;, Func&lt;TSource, TKey&gt;, TSource)](CorUtils.IDictionaryExtensions.html#CorUtils_IDictionaryExtensions_ToConcurrentDictionary__2_System_Collections_Generic_IEnumerable___0__System_Func___0___1____0_)

[IDictionaryExtensions.ToConcurrentDictionary&lt;TSource, TKey, TElement&gt;(IEnumerable&lt;TSource&gt;, Func&lt;TSource, TKey&gt;, Func&lt;TSource, TElement&gt;)](CorUtils.IDictionaryExtensions.html#CorUtils_IDictionaryExtensions_ToConcurrentDictionary__3_System_Collections_Generic_IEnumerable___0__System_Func___0___1__System_Func___0___2__)

[IDictionaryExtensions.ToConcurrentDictionary&lt;TSource, TKey, TElement&gt;(IEnumerable&lt;TSource&gt;, Func&lt;TSource, TKey&gt;, Func&lt;TSource, TElement&gt;, TElement)](CorUtils.IDictionaryExtensions.html#CorUtils_IDictionaryExtensions_ToConcurrentDictionary__3_System_Collections_Generic_IEnumerable___0__System_Func___0___1__System_Func___0___2____2_)

[IDictionaryExtensions.ToConcurrentDictionaryAsync&lt;TSource, TKey, TElement&gt;(IEnumerable&lt;TSource&gt;, Func&lt;TSource, TKey&gt;, Func&lt;TSource, Task<TElement&gt;>)](CorUtils.IDictionaryExtensions.html#CorUtils_IDictionaryExtensions_ToConcurrentDictionaryAsync__3_System_Collections_Generic_IEnumerable___0__System_Func___0___1__System_Func___0_System_Threading_Tasks_Task___2___)

[IDictionaryExtensions.ToConcurrentDictionaryAsync&lt;TSource, TKey, TElement&gt;(IEnumerable&lt;TSource&gt;, Func&lt;TSource, TKey&gt;, Func&lt;TSource, Task<TElement&gt;>, TElement)](CorUtils.IDictionaryExtensions.html#CorUtils_IDictionaryExtensions_ToConcurrentDictionaryAsync__3_System_Collections_Generic_IEnumerable___0__System_Func___0___1__System_Func___0_System_Threading_Tasks_Task___2_____2_)

[IDictionaryExtensions.ToDisposableConcurrentDictionary&lt;TSource, TKey, TElement&gt;(IEnumerable&lt;TSource&gt;, Func&lt;TSource, TKey&gt;, Func&lt;TSource, TElement&gt;)](CorUtils.IDictionaryExtensions.html#CorUtils_IDictionaryExtensions_ToDisposableConcurrentDictionary__3_System_Collections_Generic_IEnumerable___0__System_Func___0___1__System_Func___0___2__)

[IDictionaryExtensions.ToDisposableConcurrentDictionary&lt;TSource, TKey, TElement&gt;(IEnumerable&lt;TSource&gt;, Func&lt;TSource, TKey&gt;, Func&lt;TSource, TElement&gt;, TElement)](CorUtils.IDictionaryExtensions.html#CorUtils_IDictionaryExtensions_ToDisposableConcurrentDictionary__3_System_Collections_Generic_IEnumerable___0__System_Func___0___1__System_Func___0___2____2_)

[IDictionaryExtensions.ToDisposableConcurrentDictionaryAsync&lt;TSource, TKey, TElement&gt;(IEnumerable&lt;TSource&gt;, Func&lt;TSource, TKey&gt;, Func&lt;TSource, Task<TElement&gt;>)](CorUtils.IDictionaryExtensions.html#CorUtils_IDictionaryExtensions_ToDisposableConcurrentDictionaryAsync__3_System_Collections_Generic_IEnumerable___0__System_Func___0___1__System_Func___0_System_Threading_Tasks_Task___2___)

[IDictionaryExtensions.ToDisposableConcurrentDictionaryAsync&lt;TSource, TKey, TElement&gt;(IEnumerable&lt;TSource&gt;, Func&lt;TSource, TKey&gt;, Func&lt;TSource, Task<TElement&gt;>, TElement)](CorUtils.IDictionaryExtensions.html#CorUtils_IDictionaryExtensions_ToDisposableConcurrentDictionaryAsync__3_System_Collections_Generic_IEnumerable___0__System_Func___0___1__System_Func___0_System_Threading_Tasks_Task___2_____2_)

[IDictionaryExtensions.AsDictionary&lt;TKey, TValue&gt;(ConcurrentDictionary&lt;TKey, TValue&gt;)](CorUtils.IDictionaryExtensions.html#CorUtils_IDictionaryExtensions_AsDictionary__2_System_Collections_Concurrent_ConcurrentDictionary___0___1__)

[IDictionaryExtensions.AsDictionary&lt;TKey, TValue&gt;(ConcurrentDictionary&lt;TKey, TValue&gt;, TValue)](CorUtils.IDictionaryExtensions.html#CorUtils_IDictionaryExtensions_AsDictionary__2_System_Collections_Concurrent_ConcurrentDictionary___0___1____1_)

[IEnumerableExtensions.IntersectBy&lt;TFirst, TSecond&gt;(IEnumerable&lt;TFirst&gt;, IEnumerable&lt;TSecond&gt;, Func&lt;TFirst, TSecond, Boolean&gt;)](CorUtils.IEnumerableExtensions.html#CorUtils_IEnumerableExtensions_IntersectBy__2_System_Collections_Generic_IEnumerable___0__System_Collections_Generic_IEnumerable___1__System_Func___0___1_System_Boolean__)

[IEnumerableExtensions.ExceptBy&lt;TFirst, TSecond&gt;(IEnumerable&lt;TFirst&gt;, IEnumerable&lt;TSecond&gt;, Func&lt;TFirst, TSecond, Boolean&gt;)](CorUtils.IEnumerableExtensions.html#CorUtils_IEnumerableExtensions_ExceptBy__2_System_Collections_Generic_IEnumerable___0__System_Collections_Generic_IEnumerable___1__System_Func___0___1_System_Boolean__)

[IEnumerableExtensions.AddRange&lt;T&gt;(ICollection&lt;T&gt;, T\[\])](CorUtils.IEnumerableExtensions.html#CorUtils_IEnumerableExtensions_AddRange__1_System_Collections_Generic_ICollection___0____0___)

[IEnumerableExtensions.AddRange&lt;T&gt;(ICollection&lt;T&gt;, IEnumerable&lt;T&gt;)](CorUtils.IEnumerableExtensions.html#CorUtils_IEnumerableExtensions_AddRange__1_System_Collections_Generic_ICollection___0__System_Collections_Generic_IEnumerable___0__)

[IEnumerableExtensions.AddRangeIf&lt;T&gt;(ICollection&lt;T&gt;, Func&lt;T, Boolean&gt;, T\[\])](CorUtils.IEnumerableExtensions.html#CorUtils_IEnumerableExtensions_AddRangeIf__1_System_Collections_Generic_ICollection___0__System_Func___0_System_Boolean____0___)

[IEnumerableExtensions.AddRangeIfNotContains&lt;T&gt;(ICollection&lt;T&gt;, T\[\])](CorUtils.IEnumerableExtensions.html#CorUtils_IEnumerableExtensions_AddRangeIfNotContains__1_System_Collections_Generic_ICollection___0____0___)

[IEnumerableExtensions.RemoveWhere&lt;T&gt;(ICollection&lt;T&gt;, Func&lt;T, Boolean&gt;)](CorUtils.IEnumerableExtensions.html#CorUtils_IEnumerableExtensions_RemoveWhere__1_System_Collections_Generic_ICollection___0__System_Func___0_System_Boolean__)

[IEnumerableExtensions.ToHashSet&lt;T, TResult&gt;(IEnumerable&lt;T&gt;, Func&lt;T, TResult&gt;)](CorUtils.IEnumerableExtensions.html#CorUtils_IEnumerableExtensions_ToHashSet__2_System_Collections_Generic_IEnumerable___0__System_Func___0___1__)

[IEnumerableExtensions.ForEach&lt;T&gt;(IEnumerable&lt;T&gt;, Action&lt;T&gt;)](CorUtils.IEnumerableExtensions.html#CorUtils_IEnumerableExtensions_ForEach__1_System_Collections_Generic_IEnumerable___0__System_Action___0__)

[IEnumerableExtensions.ForeachAsync&lt;T&gt;(IEnumerable&lt;T&gt;, Func&lt;T, Task&gt;, Int32, CancellationToken)](CorUtils.IEnumerableExtensions.html#CorUtils_IEnumerableExtensions_ForeachAsync__1_System_Collections_Generic_IEnumerable___0__System_Func___0_System_Threading_Tasks_Task__System_Int32_System_Threading_CancellationToken_)

[IEnumerableExtensions.ForeachAsync&lt;T&gt;(IEnumerable&lt;T&gt;, Func&lt;T, Task&gt;, CancellationToken)](CorUtils.IEnumerableExtensions.html#CorUtils_IEnumerableExtensions_ForeachAsync__1_System_Collections_Generic_IEnumerable___0__System_Func___0_System_Threading_Tasks_Task__System_Threading_CancellationToken_)

[IEnumerableExtensions.SelectAsync&lt;T, TResult&gt;(IEnumerable&lt;T&gt;, Func&lt;T, Task<TResult&gt;>)](CorUtils.IEnumerableExtensions.html#CorUtils_IEnumerableExtensions_SelectAsync__2_System_Collections_Generic_IEnumerable___0__System_Func___0_System_Threading_Tasks_Task___1___)

[IEnumerableExtensions.SelectAsync&lt;T, TResult&gt;(IEnumerable&lt;T&gt;, Func&lt;T, Int32, Task<TResult&gt;>)](CorUtils.IEnumerableExtensions.html#CorUtils_IEnumerableExtensions_SelectAsync__2_System_Collections_Generic_IEnumerable___0__System_Func___0_System_Int32_System_Threading_Tasks_Task___1___)

[IEnumerableExtensions.SelectAsync&lt;T, TResult&gt;(IEnumerable&lt;T&gt;, Func&lt;T, Task<TResult&gt;>, Int32)](CorUtils.IEnumerableExtensions.html#CorUtils_IEnumerableExtensions_SelectAsync__2_System_Collections_Generic_IEnumerable___0__System_Func___0_System_Threading_Tasks_Task___1___System_Int32_)

[IEnumerableExtensions.SelectAsync&lt;T, TResult&gt;(IEnumerable&lt;T&gt;, Func&lt;T, Int32, Task<TResult&gt;>, Int32)](CorUtils.IEnumerableExtensions.html#CorUtils_IEnumerableExtensions_SelectAsync__2_System_Collections_Generic_IEnumerable___0__System_Func___0_System_Int32_System_Threading_Tasks_Task___1___System_Int32_)

[IEnumerableExtensions.ForAsync&lt;T&gt;(IEnumerable&lt;T&gt;, Func&lt;T, Int32, Task&gt;, Int32, CancellationToken)](CorUtils.IEnumerableExtensions.html#CorUtils_IEnumerableExtensions_ForAsync__1_System_Collections_Generic_IEnumerable___0__System_Func___0_System_Int32_System_Threading_Tasks_Task__System_Int32_System_Threading_CancellationToken_)

[IEnumerableExtensions.ForAsync&lt;T&gt;(IEnumerable&lt;T&gt;, Func&lt;T, Int32, Task&gt;, CancellationToken)](CorUtils.IEnumerableExtensions.html#CorUtils_IEnumerableExtensions_ForAsync__1_System_Collections_Generic_IEnumerable___0__System_Func___0_System_Int32_System_Threading_Tasks_Task__System_Threading_CancellationToken_)

[IEnumerableExtensions.MaxOrDefault&lt;TSource, TResult&gt;(IEnumerable&lt;TSource&gt;, Func&lt;TSource, TResult&gt;, TResult)](CorUtils.IEnumerableExtensions.html#CorUtils_IEnumerableExtensions_MaxOrDefault__2_System_Collections_Generic_IEnumerable___0__System_Func___0___1____1_)

[IEnumerableExtensions.MaxOrDefault&lt;TSource, TResult&gt;(IEnumerable&lt;TSource&gt;, Func&lt;TSource, TResult&gt;)](CorUtils.IEnumerableExtensions.html#CorUtils_IEnumerableExtensions_MaxOrDefault__2_System_Collections_Generic_IEnumerable___0__System_Func___0___1__)

[IEnumerableExtensions.MaxOrDefault&lt;TSource&gt;(IEnumerable&lt;TSource&gt;)](CorUtils.IEnumerableExtensions.html#CorUtils_IEnumerableExtensions_MaxOrDefault__1_System_Collections_Generic_IEnumerable___0__)

[IEnumerableExtensions.MaxOrDefault&lt;TSource&gt;(IEnumerable&lt;TSource&gt;, TSource)](CorUtils.IEnumerableExtensions.html#CorUtils_IEnumerableExtensions_MaxOrDefault__1_System_Collections_Generic_IEnumerable___0____0_)

[IEnumerableExtensions.MinOrDefault&lt;TSource, TResult&gt;(IEnumerable&lt;TSource&gt;, Func&lt;TSource, TResult&gt;)](CorUtils.IEnumerableExtensions.html#CorUtils_IEnumerableExtensions_MinOrDefault__2_System_Collections_Generic_IEnumerable___0__System_Func___0___1__)

[IEnumerableExtensions.MinOrDefault&lt;TSource, TResult&gt;(IEnumerable&lt;TSource&gt;, Func&lt;TSource, TResult&gt;, TResult)](CorUtils.IEnumerableExtensions.html#CorUtils_IEnumerableExtensions_MinOrDefault__2_System_Collections_Generic_IEnumerable___0__System_Func___0___1____1_)

[IEnumerableExtensions.MinOrDefault&lt;TSource&gt;(IEnumerable&lt;TSource&gt;)](CorUtils.IEnumerableExtensions.html#CorUtils_IEnumerableExtensions_MinOrDefault__1_System_Collections_Generic_IEnumerable___0__)

[IEnumerableExtensions.MinOrDefault&lt;TSource&gt;(IEnumerable&lt;TSource&gt;, TSource)](CorUtils.IEnumerableExtensions.html#CorUtils_IEnumerableExtensions_MinOrDefault__1_System_Collections_Generic_IEnumerable___0____0_)

[IEnumerableExtensions.StandardDeviation&lt;T, TResult&gt;(IEnumerable&lt;T&gt;, Func&lt;T, TResult&gt;)](CorUtils.IEnumerableExtensions.html#CorUtils_IEnumerableExtensions_StandardDeviation__2_System_Collections_Generic_IEnumerable___0__System_Func___0___1__)

[IEnumerableExtensions.OrderByRandom&lt;T&gt;(IEnumerable&lt;T&gt;)](CorUtils.IEnumerableExtensions.html#CorUtils_IEnumerableExtensions_OrderByRandom__1_System_Collections_Generic_IEnumerable___0__)

[IEnumerableExtensions.SequenceEqual&lt;T&gt;(IEnumerable&lt;T&gt;, IEnumerable&lt;T&gt;, Func&lt;T, T, Boolean&gt;)](CorUtils.IEnumerableExtensions.html#CorUtils_IEnumerableExtensions_SequenceEqual__1_System_Collections_Generic_IEnumerable___0__System_Collections_Generic_IEnumerable___0__System_Func___0___0_System_Boolean__)

[IEnumerableExtensions.SequenceEqual&lt;T1, T2&gt;(IEnumerable&lt;T1&gt;, IEnumerable&lt;T2&gt;, Func&lt;T1, T2, Boolean&gt;)](CorUtils.IEnumerableExtensions.html#CorUtils_IEnumerableExtensions_SequenceEqual__2_System_Collections_Generic_IEnumerable___0__System_Collections_Generic_IEnumerable___1__System_Func___0___1_System_Boolean__)

[IEnumerableExtensions.CompareChanges&lt;T1, T2&gt;(IEnumerable&lt;T1&gt;, IEnumerable&lt;T2&gt;, Func&lt;T1, T2, Boolean&gt;)](CorUtils.IEnumerableExtensions.html#CorUtils_IEnumerableExtensions_CompareChanges__2_System_Collections_Generic_IEnumerable___0__System_Collections_Generic_IEnumerable___1__System_Func___0___1_System_Boolean__)

[IEnumerableExtensions.CompareChangesPlus&lt;T1, T2&gt;(IEnumerable&lt;T1&gt;, IEnumerable&lt;T2&gt;, Func&lt;T1, T2, Boolean&gt;)](CorUtils.IEnumerableExtensions.html#CorUtils_IEnumerableExtensions_CompareChangesPlus__2_System_Collections_Generic_IEnumerable___0__System_Collections_Generic_IEnumerable___1__System_Func___0___1_System_Boolean__)

[IEnumerableExtensions.AsNotNull&lt;T&gt;(IEnumerable&lt;T&gt;)](CorUtils.IEnumerableExtensions.html#CorUtils_IEnumerableExtensions_AsNotNull__1_System_Collections_Generic_IEnumerable___0__)

[IEnumerableExtensions.WhereIf&lt;T&gt;(IEnumerable&lt;T&gt;, Boolean, Func&lt;T, Boolean&gt;)](CorUtils.IEnumerableExtensions.html#CorUtils_IEnumerableExtensions_WhereIf__1_System_Collections_Generic_IEnumerable___0__System_Boolean_System_Func___0_System_Boolean__)

[IEnumerableExtensions.WhereIf&lt;T&gt;(IEnumerable&lt;T&gt;, Func&lt;Boolean&gt;, Func&lt;T, Boolean&gt;)](CorUtils.IEnumerableExtensions.html#CorUtils_IEnumerableExtensions_WhereIf__1_System_Collections_Generic_IEnumerable___0__System_Func_System_Boolean__System_Func___0_System_Boolean__)

[ObjectExtensions.DeepClone(Object)](CorUtils.ObjectExtensions.html#CorUtils_ObjectExtensions_DeepClone_System_Object_)

[ObjectExtensions.DeepClone&lt;T&gt;(T)](CorUtils.ObjectExtensions.html#CorUtils_ObjectExtensions_DeepClone__1___0_)

[ObjectExtensions.IsNullOrEmpty&lt;T&gt;(T)](CorUtils.ObjectExtensions.html#CorUtils_ObjectExtensions_IsNullOrEmpty__1___0_)

[ObjectExtensions.IfNull&lt;T&gt;(T, T)](CorUtils.ObjectExtensions.html#CorUtils_ObjectExtensions_IfNull__1___0___0_)

[ObjectExtensions.ToJsonString(Object, JsonSerializerSettings)](CorUtils.ObjectExtensions.html#CorUtils_ObjectExtensions_ToJsonString_System_Object_Newtonsoft_Json_JsonSerializerSettings_)

[ObjectExtensions.ReferenceEquals(Object, Object)](CorUtils.ObjectExtensions.html#CorUtils_ObjectExtensions_ReferenceEquals_System_Object_System_Object_)

[ObjectExtensions.IsDefaultValue(Object)](CorUtils.ObjectExtensions.html#CorUtils_ObjectExtensions_IsDefaultValue_System_Object_)

[ObjectExtensions.Next&lt;T1, T2&gt;(T1, Func&lt;T1, T2&gt;)](CorUtils.ObjectExtensions.html#CorUtils_ObjectExtensions_Next__2___0_System_Func___0___1__)

[StringExtensions.Join&lt;T&gt;(IEnumerable&lt;T&gt;, String, Boolean)](CorUtils.StringExtensions.html#CorUtils_StringExtensions_Join__1_System_Collections_Generic_IEnumerable___0__System_String_System_Boolean_)

[GenericTypeExtensions.GetGenericTypeName(Object)](CorUtils.CommonUtils.Extensions.GenericTypeExtensions.html#CorUtils_CommonUtils_Extensions_GenericTypeExtensions_GetGenericTypeName_System_Object_)

- 

##### In This Article

[Back to top](#top) Generated by **DocFX**