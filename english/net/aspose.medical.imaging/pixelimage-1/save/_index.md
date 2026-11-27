---
title: Save
second_title: Aspose.Medical for .NET API Reference
description: Saves the image to a file the format is taken from the file extension.
type: docs
weight: 100
url: /net/aspose.medical.imaging/pixelimage-1/save/
---

## Save(string) {#save}

Saves the image to a file; the format is taken from the file extension.

```csharp
public void Save(string path)
```

| Parameter | Type | Description |
| --- | --- | --- |
| path | String | The destination file path. The extension (case-insensitive) selects the encoder with its default settings; see the remarks. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentException | *path* is empty, has no extension or has an unsupported extension. Use [`Save`](../save) to select the format explicitly. |
| ArgumentNullException | *path* is `null`. |
| [MedicalApiException](../../../aspose.medical.errors/medicalapiexception) | The image cannot be encoded. |

### Remarks

The extensions and the settings they select are:

* `.png`: [`PngImageEncoder`](../../../aspose.medical.imaging.codecs/pngimageencoder), lossless, Optimal zlib compression, greyscale detection.
* `.bmp`: [`BmpImageEncoder`](../../../aspose.medical.imaging.codecs/bmpimageencoder), lossless, uncompressed 24-bit.
* `.jpg` and `.jpeg`: [`JpegImageEncoder`](../../../aspose.medical.imaging.codecs/jpegimageencoder), lossy, quality 90, 4:4:4 chroma subsampling, greyscale detection.
* `.jxl`: [`JpegXlImageEncoder`](../../../aspose.medical.imaging.codecs/jpegxlimageencoder), lossy, quality 90, greyscale detection. Lossless JPEG XL needs an explicit `new JpegXlImageEncoder { Lossless = true }`.
* `.ppm`: binary PPM, lossless, 8-bit RGB samples.

The image is encoded into memory and then written with synchronous file calls; the file is not created when encoding fails.

Without a license the encoders of this library write the image with the evaluation watermark. The image itself is not changed, and an image that [`RenderImage`](../../../aspose.medical.dicom/dicomfile/renderimage) has already watermarked is not watermarked once more.

### See Also

* class [PixelImage&lt;TPixel&gt;](../../pixelimage-1)
* namespace [Aspose.Medical.Imaging](../../pixelimage-1)
* assembly [Aspose.Medical](../../../)

---

## Save&lt;TEncoder&gt;(string, TEncoder) {#save_2}

Saves the image to a file using the specified encoder.

```csharp
public void Save<TEncoder>(string path, TEncoder encoder)
    where TEncoder : IPixelImageEncoder
```

| Parameter | Description |
| --- | --- |
| TEncoder | The encoder type used to write the image. |
| path | The destination file path. An existing file is overwritten. |
| encoder | The encoder used to write the image. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentException | *path* is empty. |
| ArgumentNullException | *path* or *encoder* is `null`. |
| [MedicalApiException](../../../aspose.medical.errors/medicalapiexception) | The image cannot be encoded. |

### Remarks

The image is encoded into memory and then written with synchronous file calls; the file is not created when encoding fails.

The encoders of this library run on the calling thread. Any other encoder runs on the calling thread when there is no SynchronizationContext and the current TaskScheduler is Default; otherwise it runs on a thread-pool thread, so that an encoder that awaits without `ConfigureAwait(false)` cannot deadlock a single-threaded context (Windows Forms, WPF, classic ASP.NET). In every case the calling thread is blocked until the encoder completes.

### See Also

* interface [IPixelImageEncoder](../../../aspose.medical.imaging.codecs/ipixelimageencoder)
* class [PixelImage&lt;TPixel&gt;](../../pixelimage-1)
* namespace [Aspose.Medical.Imaging](../../pixelimage-1)
* assembly [Aspose.Medical](../../../)

---

## Save&lt;TEncoder&gt;(Stream, TEncoder) {#save_1}

Writes the encoded image to a stream using the specified encoder.

```csharp
public void Save<TEncoder>(Stream stream, TEncoder encoder)
    where TEncoder : IPixelImageEncoder
```

| Parameter | Description |
| --- | --- |
| TEncoder | The encoder type used to write the image. |
| stream | The destination stream. The data is written from the current position; the stream is flushed and left open. |
| encoder | The encoder used to write the image. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | *stream* or *encoder* is `null`. |
| [MedicalApiException](../../../aspose.medical.errors/medicalapiexception) | The image cannot be encoded. |

### Remarks

The image is encoded into memory and then written with synchronous stream calls; nothing is written when encoding fails.

The encoders of this library run on the calling thread. Any other encoder runs on the calling thread when there is no SynchronizationContext and the current TaskScheduler is Default; otherwise it runs on a thread-pool thread, so that an encoder that awaits without `ConfigureAwait(false)` cannot deadlock a single-threaded context (Windows Forms, WPF, classic ASP.NET). In every case the calling thread is blocked until the encoder completes.

### See Also

* interface [IPixelImageEncoder](../../../aspose.medical.imaging.codecs/ipixelimageencoder)
* class [PixelImage&lt;TPixel&gt;](../../pixelimage-1)
* namespace [Aspose.Medical.Imaging](../../pixelimage-1)
* assembly [Aspose.Medical](../../../)

<!-- DO NOT EDIT: generated by xmldocmd for Aspose.Medical.dll -->
