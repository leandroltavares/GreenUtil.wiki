## `BoletoUtil`

Boleto (brazilian  payment method) related logic
```csharp
public static class GreenUtil.String.BoletoUtil

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | GenerateBarCodeText(`String` linhaDigitavel) | Generate the barcode text from the user specified input (LINHA DIGITÁVEL) | 
| `Boolean` | ValidateBoleto(this `String` linhaDigitavel) | Validate the user specified line (LINHA DIGITÁVEL) from a boleto | 
| `Boolean` | ValidateMask(this `String` boleto) | Validate a boleto mask | 


## `CNPJUtil`

Classe para lógicas relacionadas a CNPJ
```csharp
public static class GreenUtil.String.CNPJUtil

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | ValidateCNPJ(this `String` cnpj) | Método para validar um CNPJ | 


## `CPFUtil`

Classe para lógicas relacionadas a CPF
```csharp
public static class GreenUtil.String.CPFUtil

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | ValidateCPF(this `String` cpf) | Método para validar um CPF | 


## `DateUtil`

Classe para lógicas relacionadas a datas `System.DateTime`
```csharp
public static class GreenUtil.String.DateUtil

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ToStringIfNotDefault(this `DateTime` date, `String` format) | Formata uma data como string caso ela não seja o valor padrão `System.DateTime.MinValue` | 


## `MaskUtil`

Mask utilities
```csharp
public static class GreenUtil.String.MaskUtil

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ToMaskedString(this `String` source, `StringMask` mask) | Masks a string with a specific string mask | 
| `String` | ToMaskedString(`String` source, `String` formatMask) | Masks a string with a specific string mask | 


## `RGUtil`

Classe para lógicas relacionadas a RG
```csharp
public static class GreenUtil.String.RGUtil

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | ValidateRG(this `String` rg) | Método para validar um RG | 


## `StringMask`

Commom masks
```csharp
public enum GreenUtil.String.StringMask
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | CEP | Brazilian ZIP Code (CEP) (e.g, 00000-000) | 
| `1` | CNPJ | CNPJ Mask in form  (e.g., 00.000.000/0000-00) | 
| `2` | CPF | CPF Mask in form (e.g., 000.000.000-00) | 
| `3` | RG | RG Mask in form (e.g., 00.000.000-0) | 


## `StringUtil`

Classe para lógicas relacionadas a datas `System.String`
```csharp
public static class GreenUtil.String.StringUtil

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | FromBase64(this `String` source, `Encoding` encoding = null) | Método para converter uma string a partir de Base64 | 
| `String` | FromHex(this `String` source, `Encoding` encoding = null) | Método para converter uma string de formato Hexadecimal (base16) para uma string | 
| `Boolean` | IsBase64(this `String` source) | Método para verificar se uma string está em formado Base64 | 
| `Boolean` | IsDigit(this `String` source) | Determina se um valor é um dígito decimal [0-9], números como '²' ou '³' NÂO são contabilizados | 
| `String` | KeepChars(this `String` source, `Char[]` charactersToBeKept) | Keep only | 
| `Int32` | LevenshteinDistance(this `String` a, `String` b) | Calcula a distância de Levensthein | 
| `String` | OnlyAlphaNumeric(this `String` source) | Método para deixar apenas os caracteres alfanuméricos de uma `System.String` | 
| `String` | OnlyNumbers(this `String` source) | Método para deixar apenas os caracteres numéricos de uma `System.String` | 
| `String` | RemoveChars(this `String` source, `Char[]` charactersToBeRemoved) | Remove all instances of the informed characters | 
| `String` | RemoveDiacritics(this `String` source) | Método para remover diacríticos (símbolos como acentos, cedilhas, tils, etc) de `System.String` | 
| `String` | Slice(this `String` source, `Int32` start, `Int32` end) | Fatia uma string com base em um índice de início (inclusivo) e um de final (exclusivo) | 
| `List<String>` | SplitPages(this `String` source, `StringSplitOptions` option = None) | Dividir uma string em páginas com base no indicador de nova página (page break/form feed) '\f' | 
| `String` | ToBase64(this `String` source, `Encoding` encoding = null) | Método para converter um string para Base64 | 
| `String` | ToHex(this `String` source, `Encoding` encoding = null) | Método para converter uma string para uma string em forma Hexadecimal (base16) | 
| `String` | ToSingleSpace(this `String` source) | Remove multiple white spaces | 
| `String` | ToString(this `Object` instance, `Boolean` includeProperties = True, `Boolean` includeMembers = False, `Boolean` includeDeclaredOnly = True) | Método para exibir os nomes e conteúdo das propriedades e atributos de um objeto dinâmicamente | 
| `String` | ToTitleCase(this `String` source) | Método para deixar a primeira letra de cada palavra de uma `GreenUtil.String` maíuscula. Ex. green concept, torna-se Green Concept | 


