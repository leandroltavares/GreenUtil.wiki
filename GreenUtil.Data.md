## `CacheUtil`

Cache utilities
```csharp
public static class GreenUtil.Data.CacheUtil

```

Static Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | Count | Cache elements count | 
| `Int32` | DefaultExpiration | Time offset for cache entries expiration (in minutes) | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `T` | GetOrSet(`String` key, `Func<T>` cacheCallback) |  | 
| `void` | InvalidateAll() | Invalidate the whole cache | 
| `void` | InvalidateSimilar(`String` likeKey) | Invalidate all keys thar are likely(contains) the informed as parameter | 


## `DateTimeUtil`

Logic relate do DateTime
```csharp
public static class GreenUtil.Data.DateTimeUtil

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | IsValidSQLDateTime(this `DateTime` date) | Determines whether a DateTime is a valid SQL DateTime | 


## `JsonUtil`

Classe para lógicas relacionadas a dados no formato JSON
```csharp
public static class GreenUtil.Data.JsonUtil

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `JSchema` | GenerateJsonSchema() |  | 
| `String` | GenerateJsonSchemaText() |  | 
| `T` | ParseJson(this `String` source) |  | 
| `String` | ToJson(this `T` instance) |  | 


## `MailUtil`

Classe para lógicas relacioandas a e-mail
```csharp
public static class GreenUtil.Data.MailUtil

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | SaveEml(this `MailMessage` message, `String` folderPath) | Salva a mensagem enviada por e-mail como um arquivo .eml | 
| `Boolean` | ValidateAddress(this `String` mailAddress) | Valida um endereço de e-mail | 


## `ObjectUtil`

Clsses para lógicas relacionadas a `System.Object`
```csharp
public static class GreenUtil.Data.ObjectUtil

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `T` | DeepClone(this `T` instance) |  | 


## `XMLUtil`

XML logic
```csharp
public static class GreenUtil.Data.XMLUtil

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `T` | ParseXML(this `String` xml) |  | 
| `String` | ToXml(this `T` instance) |  | 


