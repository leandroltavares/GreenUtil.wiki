## `DirectBitmap`

Class to encapsulate a Bitmap and manipulate the bits directly
```csharp
public class GreenUtil.Imaging.DirectBitmap
    : IDisposable

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Bitmap` | Bitmap | Inner Bitmap | 
| `Int32[]` | Bits | Color bits | 
| `GCHandle` | BitsHandle | Garbage collector handle | 
| `Boolean` | Disposed | Flag indicating if object was already disposed | 
| `Int32` | Height | Image height | 
| `Int32` | Width | Image width | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Dispose() | Dispose | 
| `Color` | GetPixel(`Int32` x, `Int32` y) | Gets a specific point color | 
| `void` | SetPixel(`Int32` x, `Int32` y, `Color` colour) | Sets a specific pixel color | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `DirectBitmap` | FromImage(`Image` image) | Creates a DirectBitmap from an Image | 


## `ImageUtil`

Classe para lógicas relacionadas a imagem
```csharp
public static class GreenUtil.Imaging.ImageUtil

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | Area(this `Rectangle` source) | Determines the Area of a rectangle | 
| `Bitmap` | Crop(this `Bitmap` sourceBitmap, `Rectangle` cropRectangle) | Realizar o recorte da `System.Drawing.Bitmap` fornecida | 
| `void` | FixOrientation(this `Image` source) | Fix Image orientation (EXIF) | 
| `Image` | FromBase64ToImage(this `String` source) | Converte uma `System.String` codificada em Base64 para uma imagem | 
| `String` | MimeType(this `Image` source) | Get an image MimeType | 
| `void` | Save(this `Bitmap` source, `String` fileName, `ImageFormat` imageFormat, `Double` quality = 1) | Save an image to disk | 
| `Bitmap` | Scale(this `Bitmap` source, `Int32` targetWidth, `Int32` targetHeight) | Scale an image to the desired size | 
| `Bitmap` | Scale(this `Bitmap` source, `Double` factor) | Scale an image to the desired size | 
| `String` | ToBase64(this `Image` source) | Converte uma imagem para uma string em Base64 | 


