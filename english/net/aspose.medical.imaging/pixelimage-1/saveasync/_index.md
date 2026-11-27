---
title: SaveAsync
second_title: Aspose.Medical for .NET API Reference
description: Saves the image to a file the format is taken from the file extension.
type: docs
weight: 120
url: /net/aspose.medical.imaging/pixelimage-1/saveasync/
---

## SaveAsync(string, CancellationToken) {#saveasync}

Saves the image to a file; the format is taken from the file extension.

```csharp
public ValueTask SaveAsync(string path, CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| path | String | The destination file path. The extension (case-insensitive) selects the encoder with its default settings, as listed in the remarks of [`Save`](../save): `.png`, `.bmp` and `.ppm` are lossless, `.jpg`, `.jpeg` and `.jxl` are lossy at quality 90; lossless JPEG XL needs an explicit `new JpegXlImageEncoder { Lossless = true }`. |
| cancellationToken | CancellationToken | A token that can be used to cancel the operation. |

### Return Value

A task that completes when the image has been written.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentException | *path* is empty, has no extension or has an unsupported extension. It is thrown before the file is created. |
| ArgumentNullException | *path* is `null`. |
| [MedicalApiException](../../../aspose.medical.errors/medicalapiexception) | The image cannot be encoded. |
| OperationCanceledException | The operation was canceled. |

### Remarks

The file is written while the image is encoded. When encoding fails or is canceled, the file is deleted after it is closed, so no partial file is left behind; a file that existed at *path* is overwritten when writing starts and is therefore gone as well.

### See Also

* class [PixelImage&lt;TPixel&gt;](../../pixelimage-1)
* namespace [Aspose.Medical.Imaging](../../pixelimage-1)
* assembly [Aspose.Medical](../../../)

---

## SaveAsync&lt;TEncoder&gt;(Stream, TEncoder, CancellationToken) {#saveasync_2}

Writes the encoded image to a stream using the specified encoder.

```csharp
public ValueTask SaveAsync<TEncoder>(Stream stream, TEncoder encoder, 
    CancellationToken cancellationToken = default)
    where TEncoder : IPixelImageEncoder
```

| Parameter | Description |
| --- | --- |
| TEncoder | The encoder type used to write the image. |
| stream | The destination stream. The data is written from the current position; the stream is flushed and left open. |
| encoder | The encoder used to write the image. |
| cancellationToken | A token that can be used to cancel the operation. |

### Return Value

A task that completes when the image has been written.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | *stream* or *encoder* is `null`. |
| [MedicalApiException](../../../aspose.medical.errors/medicalapiexception) | The image cannot be encoded. |
| OperationCanceledException | The operation was canceled. |

### Remarks

The stream is written while the image is encoded, so a failure or a cancellation can leave a part of the encoded image in it.

### See Also

* interface [IPixelImageEncoder](../../../aspose.medical.imaging.codecs/ipixelimageencoder)
* class [PixelImage&lt;TPixel&gt;](../../pixelimage-1)
* namespace [Aspose.Medical.Imaging](../../pixelimage-1)
* assembly [Aspose.Medical](../../../)

---

## SaveAsync&lt;TEncoder&gt;(string, TEncoder, CancellationToken) {#saveasync_3}

Saves the image to a file using the specified encoder.

```csharp
public ValueTask SaveAsync<TEncoder>(string path, TEncoder encoder, 
    CancellationToken cancellationToken = default)
    where TEncoder : IPixelImageEncoder
```

| Parameter | Description |
| --- | --- |
| TEncoder | The encoder type used to write the image. |
| path | The destination file path. An existing file is overwritten. |
| encoder | The encoder used to write the image. |
| cancellationToken | A token that can be used to cancel the operation. |

### Return Value

A task that completes when the image has been written.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentException | *path* is empty. |
| ArgumentNullException | *path* or *encoder* is `null`. |
| [MedicalApiException](../../../aspose.medical.errors/medicalapiexception) | The image cannot be encoded. |
| OperationCanceledException | The operation was canceled. |

### Remarks

The file is written while the image is encoded. When encoding fails or is canceled, the file is deleted after it is closed, so no partial file is left behind; a file that existed at *path* is overwritten when writing starts and is therefore gone as well.

### See Also

* interface [IPixelImageEncoder](../../../aspose.medical.imaging.codecs/ipixelimageencoder)
* class [PixelImage&lt;TPixel&gt;](../../pixelimage-1)
* namespace [Aspose.Medical.Imaging](../../pixelimage-1)
* assembly [Aspose.Medical](../../../)

---

## SaveAsync&lt;TEncoder&gt;(PipeWriter, TEncoder, CancellationToken) {#saveasync_1}

Writes the encoded image to a pipe writer using the specified encoder.

```csharp
public ValueTask SaveAsync<TEncoder>(PipeWriter writer, TEncoder encoder, 
    CancellationToken cancellationToken = default)
    where TEncoder : IPixelImageEncoder
```

| Parameter | Description |
| --- | --- |
| TEncoder | The encoder type used to write the image. |
| writer | The destination pipe writer. |
| encoder | The encoder used to write the image. |
| cancellationToken | A token that can be used to cancel the operation. |

### Return Value

A task that completes when the encoder has written the image.

### Remarks

The caller retains ownership of *writer* and is responsible for completing it.

### See Also

* interface [IPixelImageEncoder](../../../aspose.medical.imaging.codecs/ipixelimageencoder)
* class [PixelImage&lt;TPixel&gt;](../../pixelimage-1)
* namespace [Aspose.Medical.Imaging](../../pixelimage-1)
* assembly [Aspose.Medical](../../../)

<!-- DO NOT EDIT: generated by xmldocmd for Aspose.Medical.dll -->
