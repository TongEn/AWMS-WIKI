# CorUtils.IEnumerableExtensions

﻿

Toggle navigation

![](../logo.svg)

- 

[Show / Hide Table of Contents](#sidetoggle)

# Class IEnumerableExtensions

##### Inheritance

System.Object

IEnumerableExtensions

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
public static class IEnumerableExtensions
```

### Methods

#### AddRange&lt;T&gt;(ConcurrentBag&lt;T&gt;, T\[\])

添加多个元素

##### Declaration

```
public static void AddRange<T>(this ConcurrentBag<T> this, params T[] values)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Concurrent.ConcurrentBag&lt;T&gt; | this |     |
| T\[\] | values |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### AddRange&lt;T&gt;(ConcurrentQueue&lt;T&gt;, T\[\])

添加多个元素

##### Declaration

```
public static void AddRange<T>(this ConcurrentQueue<T> this, params T[] values)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Concurrent.ConcurrentQueue&lt;T&gt; | this |     |
| T\[\] | values |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### AddRange&lt;T&gt;(ICollection&lt;T&gt;, T\[\])

添加多个元素

##### Declaration

```
public static void AddRange<T>(this ICollection<T> this, params T[] values)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.ICollection&lt;T&gt; | this |     |
| T\[\] | values |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### AddRange&lt;T&gt;(ICollection&lt;T&gt;, IEnumerable&lt;T&gt;)

添加多个元素

##### Declaration

```
public static void AddRange<T>(this ICollection<T> this, IEnumerable<T> values)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.ICollection&lt;T&gt; | this |     |
| System.Collections.Generic.IEnumerable&lt;T&gt; | values |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### AddRangeIf&lt;T&gt;(ConcurrentBag&lt;T&gt;, Func&lt;T, Boolean&gt;, T\[\])

添加符合条件的多个元素

##### Declaration

```
public static void AddRangeIf<T>(this ConcurrentBag<T> this, Func<T, bool> predicate, params T[] values)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Concurrent.ConcurrentBag&lt;T&gt; | this |     |
| System.Func&lt;T, System.Boolean&gt; | predicate |     |
| T\[\] | values |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### AddRangeIf&lt;T&gt;(ConcurrentQueue&lt;T&gt;, Func&lt;T, Boolean&gt;, T\[\])

添加符合条件的多个元素

##### Declaration

```
public static void AddRangeIf<T>(this ConcurrentQueue<T> this, Func<T, bool> predicate, params T[] values)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Concurrent.ConcurrentQueue&lt;T&gt; | this |     |
| System.Func&lt;T, System.Boolean&gt; | predicate |     |
| T\[\] | values |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### AddRangeIf&lt;T&gt;(ICollection&lt;T&gt;, Func&lt;T, Boolean&gt;, T\[\])

添加符合条件的多个元素

##### Declaration

```
public static void AddRangeIf<T>(this ICollection<T> this, Func<T, bool> predicate, params T[] values)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.ICollection&lt;T&gt; | this |     |
| System.Func&lt;T, System.Boolean&gt; | predicate |     |
| T\[\] | values |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### AddRangeIfNotContains&lt;T&gt;(ICollection&lt;T&gt;, T\[\])

添加不重复的元素

##### Declaration

```
public static void AddRangeIfNotContains<T>(this ICollection<T> this, params T[] values)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.ICollection&lt;T&gt; | this |     |
| T\[\] | values |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### AsNotNull&lt;T&gt;(IEnumerable&lt;T&gt;)

##### Declaration

```
public static IEnumerable<T> AsNotNull<T>(this IEnumerable<T> list)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;T&gt; | list |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Collections.Generic.IEnumerable&lt;T&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### AsNotNull&lt;T&gt;(List&lt;T&gt;)

##### Declaration

```
public static List<T> AsNotNull<T>(this List<T> list)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.List&lt;T&gt; | list |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Collections.Generic.List&lt;T&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### CompareChanges&lt;T1, T2&gt;(IEnumerable&lt;T1&gt;, IEnumerable&lt;T2&gt;, Func&lt;T1, T2, Boolean&gt;)

对比两个集合哪些是新增的、删除的、修改的

##### Declaration

```
public static (List<T1> adds, List<T2> remove, List<T1> updates) CompareChanges<T1, T2>(this IEnumerable<T1> first, IEnumerable<T2> second, Func<T1, T2, bool> condition)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;T1&gt; | first |     |
| System.Collections.Generic.IEnumerable&lt;T2&gt; | second |     |
| System.Func&lt;T1, T2, System.Boolean&gt; | condition | 对比因素条件 |

##### Returns

| Type | Description |
| --- | --- |
| System.ValueTuple&lt;System.Collections.Generic.List<T1&gt;, System.Collections.Generic.List&lt;T2&gt;, System.Collections.Generic.List&lt;T1&gt;> |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T1  |     |
| T2  |     |

#### CompareChangesPlus&lt;T1, T2&gt;(IEnumerable&lt;T1&gt;, IEnumerable&lt;T2&gt;, Func&lt;T1, T2, Boolean&gt;)

对比两个集合哪些是新增的、删除的、修改的

##### Declaration

```
public static (List<T1> adds, List<T2> remove, List<(T1 first, T2 second)> updates) CompareChangesPlus<T1, T2>(this IEnumerable<T1> first, IEnumerable<T2> second, Func<T1, T2, bool> condition)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;T1&gt; | first |     |
| System.Collections.Generic.IEnumerable&lt;T2&gt; | second |     |
| System.Func&lt;T1, T2, System.Boolean&gt; | condition | 对比因素条件 |

##### Returns

| Type | Description |
| --- | --- |
| System.ValueTuple&lt;System.Collections.Generic.List<T1&gt;, System.Collections.Generic.List&lt;T2&gt;, System.Collections.Generic.List&lt;System.ValueTuple<T1, T2&gt;>> |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T1  |     |
| T2  |     |

#### Distinct&lt;T&gt;(IEnumerable&lt;T&gt;, Func&lt;T, T, Boolean&gt;)

##### Declaration

```
public static IEnumerable<T> Distinct<T>(this IEnumerable<T> source, Func<T, T, bool> comparer)
    where T : class
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;T&gt; | source |     |
| System.Func&lt;T, T, System.Boolean&gt; | comparer |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Collections.Generic.IEnumerable&lt;T&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### ExceptBy&lt;TFirst, TSecond&gt;(IEnumerable&lt;TFirst&gt;, IEnumerable&lt;TSecond&gt;, Func&lt;TFirst, TSecond, Boolean&gt;)

按字段属性判等取差集

##### Declaration

```
public static IEnumerable<TFirst> ExceptBy<TFirst, TSecond>(this IEnumerable<TFirst> first, IEnumerable<TSecond> second, Func<TFirst, TSecond, bool> condition)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;TFirst&gt; | first |     |
| System.Collections.Generic.IEnumerable&lt;TSecond&gt; | second |     |
| System.Func&lt;TFirst, TSecond, System.Boolean&gt; | condition |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Collections.Generic.IEnumerable&lt;TFirst&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TFirst |     |
| TSecond |     |

#### ForAsync&lt;T&gt;(IEnumerable&lt;T&gt;, Func&lt;T, Int32, Task&gt;, Int32, CancellationToken)

异步For

##### Declaration

```
public static async Task ForAsync<T>(this IEnumerable<T> source, Func<T, int, Task> selector, int maxParallelCount, CancellationToken cancellationToken = default(CancellationToken))
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;T&gt; | source |     |
| System.Func&lt;T, System.Int32, System.Threading.Tasks.Task&gt; | selector |     |
| System.Int32 | maxParallelCount | 最大并行数 |
| System.Threading.CancellationToken | cancellationToken | 取消口令 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### ForAsync&lt;T&gt;(IEnumerable&lt;T&gt;, Func&lt;T, Int32, Task&gt;, CancellationToken)

异步For

##### Declaration

```
public static Task ForAsync<T>(this IEnumerable<T> source, Func<T, int, Task> selector, CancellationToken cancellationToken = default(CancellationToken))
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;T&gt; | source |     |
| System.Func&lt;T, System.Int32, System.Threading.Tasks.Task&gt; | selector |     |
| System.Threading.CancellationToken | cancellationToken | 取消口令 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### ForEach&lt;T&gt;(IEnumerable&lt;T&gt;, Action&lt;T&gt;)

遍历IEnumerable

##### Declaration

```
public static void ForEach<T>(this IEnumerable<T> objs, Action<T> action)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;T&gt; | objs |     |
| System.Action&lt;T&gt; | action | 回调方法 |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### ForeachAsync&lt;T&gt;(IEnumerable&lt;T&gt;, Func&lt;T, Task&gt;, Int32, CancellationToken)

异步foreach

##### Declaration

```
public static async Task ForeachAsync<T>(this IEnumerable<T> source, Func<T, Task> action, int maxParallelCount, CancellationToken cancellationToken = default(CancellationToken))
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;T&gt; | source |     |
| System.Func&lt;T, System.Threading.Tasks.Task&gt; | action |     |
| System.Int32 | maxParallelCount | 最大并行数 |
| System.Threading.CancellationToken | cancellationToken |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### ForeachAsync&lt;T&gt;(IEnumerable&lt;T&gt;, Func&lt;T, Task&gt;, CancellationToken)

异步foreach

##### Declaration

```
public static Task ForeachAsync<T>(this IEnumerable<T> source, Func<T, Task> action, CancellationToken cancellationToken = default(CancellationToken))
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;T&gt; | source |     |
| System.Func&lt;T, System.Threading.Tasks.Task&gt; | action |     |
| System.Threading.CancellationToken | cancellationToken |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### InsertAfter&lt;T&gt;(IList&lt;T&gt;, Func&lt;T, Boolean&gt;, T)

在元素之后添加元素

##### Declaration

```
public static void InsertAfter<T>(this IList<T> list, Func<T, bool> condition, T value)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IList&lt;T&gt; | list |     |
| System.Func&lt;T, System.Boolean&gt; | condition | 条件  |
| T   | value | 值   |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### InsertAfter&lt;T&gt;(IList&lt;T&gt;, Int32, T)

在元素之后添加元素

##### Declaration

```
public static void InsertAfter<T>(this IList<T> list, int index, T value)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IList&lt;T&gt; | list |     |
| System.Int32 | index | 索引位置 |
| T   | value | 值   |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### IntersectBy&lt;TFirst, TSecond&gt;(IEnumerable&lt;TFirst&gt;, IEnumerable&lt;TSecond&gt;, Func&lt;TFirst, TSecond, Boolean&gt;)

按字段属性判等取交集

##### Declaration

```
public static IEnumerable<TFirst> IntersectBy<TFirst, TSecond>(this IEnumerable<TFirst> first, IEnumerable<TSecond> second, Func<TFirst, TSecond, bool> condition)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;TFirst&gt; | first |     |
| System.Collections.Generic.IEnumerable&lt;TSecond&gt; | second |     |
| System.Func&lt;TFirst, TSecond, System.Boolean&gt; | condition |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Collections.Generic.IEnumerable&lt;TFirst&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TFirst |     |
| TSecond |     |

#### MaxOrDefault&lt;TSource&gt;(IEnumerable&lt;TSource&gt;)

取最大值

##### Declaration

```
public static TSource MaxOrDefault<TSource>(this IEnumerable<TSource> source)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;TSource&gt; | source |     |

##### Returns

| Type | Description |
| --- | --- |
| TSource |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TSource |     |

#### MaxOrDefault&lt;TSource&gt;(IEnumerable&lt;TSource&gt;, TSource)

取最大值

##### Declaration

```
public static TSource MaxOrDefault<TSource>(this IEnumerable<TSource> source, TSource defaultValue)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;TSource&gt; | source |     |
| TSource | defaultValue |     |

##### Returns

| Type | Description |
| --- | --- |
| TSource |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TSource |     |

#### MaxOrDefault&lt;TSource&gt;(IQueryable&lt;TSource&gt;)

取最大值

##### Declaration

```
public static TSource MaxOrDefault<TSource>(this IQueryable<TSource> source)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Linq.IQueryable&lt;TSource&gt; | source |     |

##### Returns

| Type | Description |
| --- | --- |
| TSource |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TSource |     |

#### MaxOrDefault&lt;TSource&gt;(IQueryable&lt;TSource&gt;, TSource)

取最大值

##### Declaration

```
public static TSource MaxOrDefault<TSource>(this IQueryable<TSource> source, TSource defaultValue)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Linq.IQueryable&lt;TSource&gt; | source |     |
| TSource | defaultValue |     |

##### Returns

| Type | Description |
| --- | --- |
| TSource |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TSource |     |

#### MaxOrDefault&lt;TSource, TResult&gt;(IEnumerable&lt;TSource&gt;, Func&lt;TSource, TResult&gt;)

取最大值

##### Declaration

```
public static TResult MaxOrDefault<TSource, TResult>(this IEnumerable<TSource> source, Func<TSource, TResult> selector)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;TSource&gt; | source |     |
| System.Func&lt;TSource, TResult&gt; | selector |     |

##### Returns

| Type | Description |
| --- | --- |
| TResult |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TSource |     |
| TResult |     |

#### MaxOrDefault&lt;TSource, TResult&gt;(IEnumerable&lt;TSource&gt;, Func&lt;TSource, TResult&gt;, TResult)

取最大值

##### Declaration

```
public static TResult MaxOrDefault<TSource, TResult>(this IEnumerable<TSource> source, Func<TSource, TResult> selector, TResult defaultValue)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;TSource&gt; | source |     |
| System.Func&lt;TSource, TResult&gt; | selector |     |
| TResult | defaultValue |     |

##### Returns

| Type | Description |
| --- | --- |
| TResult |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TSource |     |
| TResult |     |

#### MaxOrDefault&lt;TSource, TResult&gt;(IQueryable&lt;TSource&gt;, Expression&lt;Func<TSource, TResult&gt;>)

取最大值

##### Declaration

```
public static TResult MaxOrDefault<TSource, TResult>(this IQueryable<TSource> source, Expression<Func<TSource, TResult>> selector)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Linq.IQueryable&lt;TSource&gt; | source |     |
| System.Linq.Expressions.Expression&lt;System.Func<TSource, TResult&gt;> | selector |     |

##### Returns

| Type | Description |
| --- | --- |
| TResult |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TSource |     |
| TResult |     |

#### MaxOrDefault&lt;TSource, TResult&gt;(IQueryable&lt;TSource&gt;, Expression&lt;Func<TSource, TResult&gt;>, TResult)

取最大值

##### Declaration

```
public static TResult MaxOrDefault<TSource, TResult>(this IQueryable<TSource> source, Expression<Func<TSource, TResult>> selector, TResult defaultValue)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Linq.IQueryable&lt;TSource&gt; | source |     |
| System.Linq.Expressions.Expression&lt;System.Func<TSource, TResult&gt;> | selector |     |
| TResult | defaultValue |     |

##### Returns

| Type | Description |
| --- | --- |
| TResult |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TSource |     |
| TResult |     |

#### MinOrDefault&lt;TSource&gt;(IEnumerable&lt;TSource&gt;)

取最小值

##### Declaration

```
public static TSource MinOrDefault<TSource>(this IEnumerable<TSource> source)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;TSource&gt; | source |     |

##### Returns

| Type | Description |
| --- | --- |
| TSource |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TSource |     |

#### MinOrDefault&lt;TSource&gt;(IEnumerable&lt;TSource&gt;, TSource)

取最小值

##### Declaration

```
public static TSource MinOrDefault<TSource>(this IEnumerable<TSource> source, TSource defaultValue)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;TSource&gt; | source |     |
| TSource | defaultValue |     |

##### Returns

| Type | Description |
| --- | --- |
| TSource |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TSource |     |

#### MinOrDefault&lt;TSource&gt;(IQueryable&lt;TSource&gt;)

取最小值

##### Declaration

```
public static TSource MinOrDefault<TSource>(this IQueryable<TSource> source)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Linq.IQueryable&lt;TSource&gt; | source |     |

##### Returns

| Type | Description |
| --- | --- |
| TSource |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TSource |     |

#### MinOrDefault&lt;TSource&gt;(IQueryable&lt;TSource&gt;, TSource)

取最小值

##### Declaration

```
public static TSource MinOrDefault<TSource>(this IQueryable<TSource> source, TSource defaultValue)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Linq.IQueryable&lt;TSource&gt; | source |     |
| TSource | defaultValue |     |

##### Returns

| Type | Description |
| --- | --- |
| TSource |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TSource |     |

#### MinOrDefault&lt;TSource, TResult&gt;(IEnumerable&lt;TSource&gt;, Func&lt;TSource, TResult&gt;)

取最小值

##### Declaration

```
public static TResult MinOrDefault<TSource, TResult>(this IEnumerable<TSource> source, Func<TSource, TResult> selector)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;TSource&gt; | source |     |
| System.Func&lt;TSource, TResult&gt; | selector |     |

##### Returns

| Type | Description |
| --- | --- |
| TResult |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TSource |     |
| TResult |     |

#### MinOrDefault&lt;TSource, TResult&gt;(IEnumerable&lt;TSource&gt;, Func&lt;TSource, TResult&gt;, TResult)

取最小值

##### Declaration

```
public static TResult MinOrDefault<TSource, TResult>(this IEnumerable<TSource> source, Func<TSource, TResult> selector, TResult defaultValue)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;TSource&gt; | source |     |
| System.Func&lt;TSource, TResult&gt; | selector |     |
| TResult | defaultValue |     |

##### Returns

| Type | Description |
| --- | --- |
| TResult |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TSource |     |
| TResult |     |

#### MinOrDefault&lt;TSource, TResult&gt;(IQueryable&lt;TSource&gt;, Expression&lt;Func<TSource, TResult&gt;>)

取最小值

##### Declaration

```
public static TResult MinOrDefault<TSource, TResult>(this IQueryable<TSource> source, Expression<Func<TSource, TResult>> selector)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Linq.IQueryable&lt;TSource&gt; | source |     |
| System.Linq.Expressions.Expression&lt;System.Func<TSource, TResult&gt;> | selector |     |

##### Returns

| Type | Description |
| --- | --- |
| TResult |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TSource |     |
| TResult |     |

#### MinOrDefault&lt;TSource, TResult&gt;(IQueryable&lt;TSource&gt;, Expression&lt;Func<TSource, TResult&gt;>, TResult)

取最小值

##### Declaration

```
public static TResult MinOrDefault<TSource, TResult>(this IQueryable<TSource> source, Expression<Func<TSource, TResult>> selector, TResult defaultValue)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Linq.IQueryable&lt;TSource&gt; | source |     |
| System.Linq.Expressions.Expression&lt;System.Func<TSource, TResult&gt;> | selector |     |
| TResult | defaultValue |     |

##### Returns

| Type | Description |
| --- | --- |
| TResult |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| TSource |     |
| TResult |     |

#### OrderByRandom&lt;T&gt;(IEnumerable&lt;T&gt;)

随机排序

##### Declaration

```
public static IOrderedEnumerable<T> OrderByRandom<T>(this IEnumerable<T> source)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;T&gt; | source |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Linq.IOrderedEnumerable&lt;T&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### RemoveWhere&lt;T&gt;(ICollection&lt;T&gt;, Func&lt;T, Boolean&gt;)

移除符合条件的元素

##### Declaration

```
public static void RemoveWhere<T>(this ICollection<T> this, Func<T, bool> where)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.ICollection&lt;T&gt; | this |     |
| System.Func&lt;T, System.Boolean&gt; | where |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### SelectAsync&lt;T, TResult&gt;(IEnumerable&lt;T&gt;, Func&lt;T, Int32, Task<TResult&gt;>)

异步Select

##### Declaration

```
public static Task<TResult[]> SelectAsync<T, TResult>(this IEnumerable<T> source, Func<T, int, Task<TResult>> selector)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;T&gt; | source |     |
| System.Func&lt;T, System.Int32, System.Threading.Tasks.Task<TResult&gt;> | selector |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;TResult\[\]&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |
| TResult |     |

#### SelectAsync&lt;T, TResult&gt;(IEnumerable&lt;T&gt;, Func&lt;T, Int32, Task<TResult&gt;>, Int32)

异步Select

##### Declaration

```
public static async Task<List<TResult>> SelectAsync<T, TResult>(this IEnumerable<T> source, Func<T, int, Task<TResult>> selector, int maxParallelCount)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;T&gt; | source |     |
| System.Func&lt;T, System.Int32, System.Threading.Tasks.Task<TResult&gt;> | selector |     |
| System.Int32 | maxParallelCount | 最大并行数 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Collections.Generic.List<TResult&gt;> |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |
| TResult |     |

#### SelectAsync&lt;T, TResult&gt;(IEnumerable&lt;T&gt;, Func&lt;T, Task<TResult&gt;>)

异步Select

##### Declaration

```
public static Task<TResult[]> SelectAsync<T, TResult>(this IEnumerable<T> source, Func<T, Task<TResult>> selector)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;T&gt; | source |     |
| System.Func&lt;T, System.Threading.Tasks.Task<TResult&gt;> | selector |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;TResult\[\]&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |
| TResult |     |

#### SelectAsync&lt;T, TResult&gt;(IEnumerable&lt;T&gt;, Func&lt;T, Task<TResult&gt;>, Int32)

异步Select

##### Declaration

```
public static async Task<List<TResult>> SelectAsync<T, TResult>(this IEnumerable<T> source, Func<T, Task<TResult>> selector, int maxParallelCount)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;T&gt; | source |     |
| System.Func&lt;T, System.Threading.Tasks.Task<TResult&gt;> | selector |     |
| System.Int32 | maxParallelCount | 最大并行数 |

##### Returns

| Type | Description |
| --- | --- |
| System.Threading.Tasks.Task&lt;System.Collections.Generic.List<TResult&gt;> |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |
| TResult |     |

#### SequenceEqual&lt;T&gt;(IEnumerable&lt;T&gt;, IEnumerable&lt;T&gt;, Func&lt;T, T, Boolean&gt;)

序列相等

##### Declaration

```
public static bool SequenceEqual<T>(this IEnumerable<T> first, IEnumerable<T> second, Func<T, T, bool> condition)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;T&gt; | first |     |
| System.Collections.Generic.IEnumerable&lt;T&gt; | second |     |
| System.Func&lt;T, T, System.Boolean&gt; | condition |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Boolean |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### SequenceEqual&lt;T1, T2&gt;(IEnumerable&lt;T1&gt;, IEnumerable&lt;T2&gt;, Func&lt;T1, T2, Boolean&gt;)

序列相等

##### Declaration

```
public static bool SequenceEqual<T1, T2>(this IEnumerable<T1> first, IEnumerable<T2> second, Func<T1, T2, bool> condition)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;T1&gt; | first |     |
| System.Collections.Generic.IEnumerable&lt;T2&gt; | second |     |
| System.Func&lt;T1, T2, System.Boolean&gt; | condition |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Boolean |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T1  |     |
| T2  |     |

#### StandardDeviation(IEnumerable&lt;Double&gt;)

标准差

##### Declaration

```
public static double StandardDeviation(this IEnumerable<double> source)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;System.Double&gt; | source |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Double |     |

#### StandardDeviation&lt;T&gt;(IEnumerable&lt;T&gt;)

标准差

##### Declaration

```
public static T StandardDeviation<T>(this IEnumerable<T> source)
    where T : IConvertible
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;T&gt; | source |     |

##### Returns

| Type | Description |
| --- | --- |
| T   |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### StandardDeviation&lt;T, TResult&gt;(IEnumerable&lt;T&gt;, Func&lt;T, TResult&gt;)

标准差

##### Declaration

```
public static TResult StandardDeviation<T, TResult>(this IEnumerable<T> source, Func<T, TResult> selector)
    where TResult : IConvertible
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;T&gt; | source |     |
| System.Func&lt;T, TResult&gt; | selector |     |

##### Returns

| Type | Description |
| --- | --- |
| TResult |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |
| TResult |     |

#### ToHashSet&lt;T, TResult&gt;(IEnumerable&lt;T&gt;, Func&lt;T, TResult&gt;)

转HashSet

##### Declaration

```
public static HashSet<TResult> ToHashSet<T, TResult>(this IEnumerable<T> source, Func<T, TResult> selector)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;T&gt; | source |     |
| System.Func&lt;T, TResult&gt; | selector |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Collections.Generic.HashSet&lt;TResult&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |
| TResult |     |

#### WhereIf&lt;T&gt;(IEnumerable&lt;T&gt;, Boolean, Func&lt;T, Boolean&gt;)

##### Declaration

```
public static IEnumerable<T> WhereIf<T>(this IEnumerable<T> source, bool condition, Func<T, bool> where)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;T&gt; | source |     |
| System.Boolean | condition |     |
| System.Func&lt;T, System.Boolean&gt; | where |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Collections.Generic.IEnumerable&lt;T&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### WhereIf&lt;T&gt;(IEnumerable&lt;T&gt;, Func&lt;Boolean&gt;, Func&lt;T, Boolean&gt;)

##### Declaration

```
public static IEnumerable<T> WhereIf<T>(this IEnumerable<T> source, Func<bool> condition, Func<T, bool> where)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Collections.Generic.IEnumerable&lt;T&gt; | source |     |
| System.Func&lt;System.Boolean&gt; | condition |     |
| System.Func&lt;T, System.Boolean&gt; | where |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Collections.Generic.IEnumerable&lt;T&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### WhereIf&lt;T&gt;(IQueryable&lt;T&gt;, Boolean, Expression&lt;Func<T, Boolean&gt;>)

##### Declaration

```
public static IQueryable<T> WhereIf<T>(this IQueryable<T> source, bool condition, Expression<Func<T, bool>> where)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Linq.IQueryable&lt;T&gt; | source |     |
| System.Boolean | condition |     |
| System.Linq.Expressions.Expression&lt;System.Func<T, System.Boolean&gt;> | where |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Linq.IQueryable&lt;T&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

#### WhereIf&lt;T&gt;(IQueryable&lt;T&gt;, Func&lt;Boolean&gt;, Expression&lt;Func<T, Boolean&gt;>)

##### Declaration

```
public static IQueryable<T> WhereIf<T>(this IQueryable<T> source, Func<bool> condition, Expression<Func<T, bool>> where)
```

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Linq.IQueryable&lt;T&gt; | source |     |
| System.Func&lt;System.Boolean&gt; | condition |     |
| System.Linq.Expressions.Expression&lt;System.Func<T, System.Boolean&gt;> | where |     |

##### Returns

| Type | Description |
| --- | --- |
| System.Linq.IQueryable&lt;T&gt; |     |

##### Type Parameters

| Name | Description |
| --- | --- |
| T   |     |

- 

##### In This Article

[Back to top](#top) Generated by **DocFX**