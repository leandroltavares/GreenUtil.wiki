## `DirectoryUtil`

Classe para lógicas relacionadas a `System.IO.Directory`
```csharp
public static class GreenUtil.IO.DirectoryUtil

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEnumerable<ValueTuple<String, Match>>` | GetFilesByRegex(`String` path, `String` pattern, `SearchOption` searchOption) | Obtem os arquivos através de uma expressão regular, para buscar por extensões utilize apenas o .txt | 


## `FileUtil`

Classe para lógicas relacionadas a `System.IO.File`
```csharp
public static class GreenUtil.IO.FileUtil

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Encoding` | GetEncodingFromBOM(`String` path) | Determina o Encoding de um documento com base no BOM do arquivo | 
| `Decimal` | GetFileSize(`String` filePath, `Magnitude` magnitude = MB) | Obtém o tamanho de arquivo em na magnitude informada | 
| `Boolean` | IsFileAvailable(this `String` filePath) | Determina se o arquivo está disponível para uso exclusivo (escrita e leitura) | 
| `String` | ReplaceInvalidPathChars(this `String` filePath) | Remove caracteres inválidos do caminho e nome do arquivo | 
| `void` | Save(this `Stream` stream, `String` filePath) | Salva um `System.IO.Stream` em arquivo | 


## `Magnitude`

Bytes Magnitude
```csharp
public enum GreenUtil.IO.Magnitude
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `1` | KB | Kilobyte | 
| `2` | MB | Megabyte | 
| `3` | GB | Gigabyte | 
| `4` | TB | Terabyte | 
| `5` | PB | Petabyte | 
| `6` | EB | Exabyte | 
| `7` | ZB | Zettabyte | 
| `8` | YB | Yottabyte | 


