## `DictionaryUtil`

Classe para lógicas relacionadas a dicionários
```csharp
public static class GreenUtil.Collections.DictionaryUtil

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Dictionary<TKey, List<TValue>>` | ToDictionaryList(this `IEnumerable<TValue>` list, `Func<TValue, TKey>` keySelector) |  | 


## `IEnumerableUtil`

Classe para lógicas relacionadas a `System.Collections.Generic.IEnumerable`1`
```csharp
public static class GreenUtil.Collections.IEnumerableUtil

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Contains(this `IEnumerable<T>` source, `IEnumerable<T>` other) |  | 
| `IEnumerable<TSource>` | DistinctBy(this `IEnumerable<TSource>` source, `Func<TSource, TKey>` keySelector) |  | 
| `IEnumerable<T>` | Shuffle(this `IEnumerable<T>` source) |  | 
| `String` | ToString(this `IEnumerable<T>` source, `String` separator = ,, `String` prefix = , `String` suffix = ) |  | 


