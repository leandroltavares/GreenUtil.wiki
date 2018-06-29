## `AsymmetricCryptoUtil`

Classe para lógicas relacionada a criptografia assimétrica
```csharp
public class GreenUtil.Crypto.AsymmetricCryptoUtil

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Byte[]` | Decrypt(`Byte[]` data, `Int32` keySize, `String` publicAndPrivateKeyXml) | Método para descriptografar um array de `System.Byte` | 
| `Byte[]` | Decrypt(`Byte[]` data, `Int32` keySize, `RSAParameters` publicAndPrivateKey) | Método para descriptografar um array de `System.Byte` | 
| `String` | DecryptText(`String` text, `Int32` keySize, `String` publicAndPrivateKeyXml) | Método para descriptografar um texto | 
| `String` | DecryptText(`String` text, `Int32` keySize, `RSAParameters` publicAndPrivateKey) | Método para descriptografar um texto | 
| `Byte[]` | Encrypt(`Byte[]` data, `Int32` keySize, `String` publicKeyXml) | Método para criptografar um array de `System.Byte` | 
| `Byte[]` | Encrypt(`Byte[]` data, `Int32` keySize, `RSAParameters` publicKey) | Método para criptografar um array de `System.Byte` | 
| `String` | EncryptText(`String` text, `Int32` keySize, `String` publicKeyXml) | Método pra criptografar um texto | 
| `String` | EncryptText(`String` text, `Int32` keySize, `RSAParameters` publicKey) | Método pra criptografar um texto | 
| `void` | GenerateKeys(`Int32` keySize, `String&` publicKey, `String&` publicAndPrivateKey) | Gera um par de chaves dado o tamanho da chave, retornando as chave como XML | 
| `void` | GenerateKeys(`Int32` keySize, `RSAParameters&` publicKey, `RSAParameters&` publicAndPrivateKey) | Gera um par de chaves dado o tamanho da chave, retornando as chave como XML | 
| `Int32` | GetMaxDataLength(`Int32` keySize) | Obtem o tamanho máximo dos dados a serem criptografados com base na chave | 
| `Boolean` | IsKeySizeValid(`Int32` keySize) | Determina se o tamanho de uma chave é válida | 


## `HashUtil`

Classe para lógicas relacionadas a hashing
```csharp
public static class GreenUtil.Crypto.HashUtil

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ToMD5(this `String` source, `Encoding` encoding = null) | Calcula o MD5 de uma `System.String` | 
| `String` | ToMD5(this `FileInfo` file) | Calcula o MD5 de uma `System.String` | 
| `String` | ToMD5(this `Byte[]` data) | Calcula o MD5 de uma `System.String` | 
| `String` | ToSHA1(this `String` source, `Encoding` encoding = null) | Calcula o SHA1 de uma `System.String` | 
| `String` | ToSHA1(this `FileInfo` file) | Calcula o SHA1 de uma `System.String` | 
| `String` | ToSHA1(this `Byte[]` data) | Calcula o SHA1 de uma `System.String` | 


## `SymmetricCryptoUtil`

Classe para lógicas relacionada a criptografia simétrica
```csharp
public static class GreenUtil.Crypto.SymmetricCryptoUtil

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Byte[]` | Decrypt(`Byte[]` data, `String` password, `String` salt) | Método para descriptografar um array de `System.Byte` | 
| `String` | DecryptText(`String` text, `String` password, `String` salt) | Método para descriptografar uma `System.String` | 
| `Byte[]` | Encrypt(`Byte[]` data, `String` password, `String` salt) | Método para criptografar um array de `System.Byte` | 
| `String` | EncryptText(`String` text, `String` password, `String` salt) | Método para criptografar uma `System.String` | 


