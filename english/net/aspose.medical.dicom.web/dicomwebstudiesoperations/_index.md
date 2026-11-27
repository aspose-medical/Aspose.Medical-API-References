---
title: DicomWebStudiesOperations
second_title: Aspose.Medical for .NET API Reference
description: Provides QIDO-RS WADO-RS and STOW-RS operations for study resources.
type: docs
weight: 3580
url: /net/aspose.medical.dicom.web/dicomwebstudiesoperations/
---

## DicomWebStudiesOperations class

Provides QIDO-RS, WADO-RS, and STOW-RS operations for study resources.

```csharp
public sealed class DicomWebStudiesOperations
```

## Methods

| Name | Description |
| --- | --- |
| [RetrieveBulkDataAsync](../../aspose.medical.dicom.web/dicomwebstudiesoperations/retrievebulkdataasync)(string, DicomWebRetrieveOptions?, CancellationToken) | Retrieves the bulk data resource identified by a BulkDataURI reference. |
| [RetrieveFramesAsync](../../aspose.medical.dicom.web/dicomwebstudiesoperations/retrieveframesasync)(string, string, string, IReadOnlyCollection&lt;int&gt;, DicomWebRetrieveOptions?, CancellationToken) | Retrieves selected frames from a DICOM instance. |
| [RetrieveFrameThumbnailAsync](../../aspose.medical.dicom.web/dicomwebstudiesoperations/retrieveframethumbnailasync)(string, string, string, IReadOnlyCollection&lt;int&gt;, DicomWebRenderOptions?, CancellationToken) | Retrieves thumbnail representations of selected frames from a DICOM instance. |
| [RetrieveInstanceAsync](../../aspose.medical.dicom.web/dicomwebstudiesoperations/retrieveinstanceasync)(string, string, string, DicomWebRetrieveOptions?, CancellationToken) | Retrieves a DICOM instance. |
| [RetrieveInstanceBulkDataAsync](../../aspose.medical.dicom.web/dicomwebstudiesoperations/retrieveinstancebulkdataasync)(string, string, string, DicomWebRetrieveOptions?, CancellationToken) | Retrieves bulk data for a DICOM instance. |
| [RetrieveInstanceMetadataAsync](../../aspose.medical.dicom.web/dicomwebstudiesoperations/retrieveinstancemetadataasync)(string, string, string, DicomWebRetrieveOptions?, CancellationToken) | Retrieves metadata for a DICOM instance. |
| [RetrieveInstancePixelDataAsync](../../aspose.medical.dicom.web/dicomwebstudiesoperations/retrieveinstancepixeldataasync)(string, string, string, DicomWebRetrieveOptions?, CancellationToken) | Retrieves pixel data for a DICOM instance. |
| [RetrieveInstanceThumbnailAsync](../../aspose.medical.dicom.web/dicomwebstudiesoperations/retrieveinstancethumbnailasync)(string, string, string, DicomWebRenderOptions?, CancellationToken) | Retrieves a thumbnail representation of a DICOM instance. |
| [RetrieveRendered3DFramesAsync](../../aspose.medical.dicom.web/dicomwebstudiesoperations/retrieverendered3dframesasync)(string, string, string, IReadOnlyCollection&lt;int&gt;, DicomWebRenderOptions?, CancellationToken) | Retrieves rendered 3D representations of selected frames from a DICOM instance. |
| [RetrieveRendered3DInstanceAsync](../../aspose.medical.dicom.web/dicomwebstudiesoperations/retrieverendered3dinstanceasync)(string, string, string, DicomWebRenderOptions?, CancellationToken) | Retrieves a rendered 3D representation of a DICOM instance. |
| [RetrieveRendered3DSeriesAsync](../../aspose.medical.dicom.web/dicomwebstudiesoperations/retrieverendered3dseriesasync)(string, string, DicomWebRenderOptions?, CancellationToken) | Retrieves a rendered 3D representation of a series. |
| [RetrieveRendered3DStudyAsync](../../aspose.medical.dicom.web/dicomwebstudiesoperations/retrieverendered3dstudyasync)(string, DicomWebRenderOptions?, CancellationToken) | Retrieves a rendered 3D representation of a study. |
| [RetrieveRenderedFramesAsync](../../aspose.medical.dicom.web/dicomwebstudiesoperations/retrieverenderedframesasync)(string, string, string, IReadOnlyCollection&lt;int&gt;, DicomWebRenderOptions?, CancellationToken) | Retrieves rendered representations of selected frames from a DICOM instance. |
| [RetrieveRenderedInstanceAsync](../../aspose.medical.dicom.web/dicomwebstudiesoperations/retrieverenderedinstanceasync)(string, string, string, DicomWebRenderOptions?, CancellationToken) | Retrieves a rendered representation of a DICOM instance. |
| [RetrieveRenderedMprFramesAsync](../../aspose.medical.dicom.web/dicomwebstudiesoperations/retrieverenderedmprframesasync)(string, string, string, IReadOnlyCollection&lt;int&gt;, DicomWebRenderOptions?, CancellationToken) | Retrieves rendered multiplanar reconstructions of selected frames from a DICOM instance. |
| [RetrieveRenderedMprInstanceAsync](../../aspose.medical.dicom.web/dicomwebstudiesoperations/retrieverenderedmprinstanceasync)(string, string, string, DicomWebRenderOptions?, CancellationToken) | Retrieves a rendered multiplanar reconstruction of a DICOM instance. |
| [RetrieveRenderedMprSeriesAsync](../../aspose.medical.dicom.web/dicomwebstudiesoperations/retrieverenderedmprseriesasync)(string, string, DicomWebRenderOptions?, CancellationToken) | Retrieves a rendered multiplanar reconstruction of a series. |
| [RetrieveRenderedMprStudyAsync](../../aspose.medical.dicom.web/dicomwebstudiesoperations/retrieverenderedmprstudyasync)(string, DicomWebRenderOptions?, CancellationToken) | Retrieves a rendered multiplanar reconstruction of a study. |
| [RetrieveRenderedSeriesAsync](../../aspose.medical.dicom.web/dicomwebstudiesoperations/retrieverenderedseriesasync)(string, string, DicomWebRenderOptions?, CancellationToken) | Retrieves a rendered representation of a series. |
| [RetrieveRenderedStudyAsync](../../aspose.medical.dicom.web/dicomwebstudiesoperations/retrieverenderedstudyasync)(string, DicomWebRenderOptions?, CancellationToken) | Retrieves a rendered representation of a study. |
| [RetrieveSeriesAsync](../../aspose.medical.dicom.web/dicomwebstudiesoperations/retrieveseriesasync)(string, string, DicomWebRetrieveOptions?, CancellationToken) | Retrieves all instances in a series. |
| [RetrieveSeriesBulkDataAsync](../../aspose.medical.dicom.web/dicomwebstudiesoperations/retrieveseriesbulkdataasync)(string, string, DicomWebRetrieveOptions?, CancellationToken) | Retrieves bulk data for a series. |
| [RetrieveSeriesMetadataAsync](../../aspose.medical.dicom.web/dicomwebstudiesoperations/retrieveseriesmetadataasync)(string, string, DicomWebRetrieveOptions?, CancellationToken) | Retrieves metadata for all instances in a series. |
| [RetrieveSeriesPixelDataAsync](../../aspose.medical.dicom.web/dicomwebstudiesoperations/retrieveseriespixeldataasync)(string, string, DicomWebRetrieveOptions?, CancellationToken) | Retrieves pixel data for a series. |
| [RetrieveSeriesThumbnailAsync](../../aspose.medical.dicom.web/dicomwebstudiesoperations/retrieveseriesthumbnailasync)(string, string, DicomWebRenderOptions?, CancellationToken) | Retrieves a thumbnail representation of a series. |
| [RetrieveStudyAsync](../../aspose.medical.dicom.web/dicomwebstudiesoperations/retrievestudyasync)(string, DicomWebRetrieveOptions?, CancellationToken) | Retrieves all instances in a study. |
| [RetrieveStudyBulkDataAsync](../../aspose.medical.dicom.web/dicomwebstudiesoperations/retrievestudybulkdataasync)(string, DicomWebRetrieveOptions?, CancellationToken) | Retrieves bulk data for a study. |
| [RetrieveStudyMetadataAsync](../../aspose.medical.dicom.web/dicomwebstudiesoperations/retrievestudymetadataasync)(string, DicomWebRetrieveOptions?, CancellationToken) | Retrieves metadata for all instances in a study. |
| [RetrieveStudyPixelDataAsync](../../aspose.medical.dicom.web/dicomwebstudiesoperations/retrievestudypixeldataasync)(string, DicomWebRetrieveOptions?, CancellationToken) | Retrieves pixel data for a study. |
| [RetrieveStudyThumbnailAsync](../../aspose.medical.dicom.web/dicomwebstudiesoperations/retrievestudythumbnailasync)(string, DicomWebRenderOptions?, CancellationToken) | Retrieves a thumbnail representation of a study. |
| [SearchAsync](../../aspose.medical.dicom.web/dicomwebstudiesoperations/searchasync)(DicomWebSearchOptions, CancellationToken) | Searches studies using the supplied matching and result controls. |
| [SearchInstancesAsync](../../aspose.medical.dicom.web/dicomwebstudiesoperations/searchinstancesasync#searchinstancesasync)(DicomWebSearchOptions, CancellationToken) | Searches instances across all studies and series. |
| [SearchInstancesAsync](../../aspose.medical.dicom.web/dicomwebstudiesoperations/searchinstancesasync#searchinstancesasync_1)(string, DicomWebSearchOptions?, CancellationToken) | Searches instances in a study. |
| [SearchInstancesAsync](../../aspose.medical.dicom.web/dicomwebstudiesoperations/searchinstancesasync#searchinstancesasync_2)(string, string, DicomWebSearchOptions?, CancellationToken) | Searches instances in a series. |
| [SearchSeriesAsync](../../aspose.medical.dicom.web/dicomwebstudiesoperations/searchseriesasync#searchseriesasync)(DicomWebSearchOptions, CancellationToken) | Searches series across all studies. |
| [SearchSeriesAsync](../../aspose.medical.dicom.web/dicomwebstudiesoperations/searchseriesasync#searchseriesasync_1)(string, DicomWebSearchOptions?, CancellationToken) | Searches series in a study. |
| [StoreAsync](../../aspose.medical.dicom.web/dicomwebstudiesoperations/storeasync#storeasync)(DicomFile, DicomWebRequestOptions?, CancellationToken) | Stores one DICOM Part 10 instance without constraining the target study. |
| [StoreAsync](../../aspose.medical.dicom.web/dicomwebstudiesoperations/storeasync#storeasync_1)(DicomWebContent, DicomWebRequestOptions?, CancellationToken) | Stores caller-provided DICOMweb content without constraining the target study. |
| [StoreAsync](../../aspose.medical.dicom.web/dicomwebstudiesoperations/storeasync#storeasync_2)(IAsyncEnumerable&lt;DicomFile&gt;, DicomWebRequestOptions?, CancellationToken) | Streams asynchronously produced DICOM Part 10 instances without constraining the target study. |
| [StoreAsync](../../aspose.medical.dicom.web/dicomwebstudiesoperations/storeasync#storeasync_3)(IEnumerable&lt;DicomFile&gt;, DicomWebRequestOptions?, CancellationToken) | Streams DICOM Part 10 instances from a synchronous sequence without constraining the target study. |
| [StoreStudyAsync](../../aspose.medical.dicom.web/dicomwebstudiesoperations/storestudyasync#storestudyasync)(string, DicomFile, DicomWebRequestOptions?, CancellationToken) | Stores one DICOM Part 10 instance in a specified study. |
| [StoreStudyAsync](../../aspose.medical.dicom.web/dicomwebstudiesoperations/storestudyasync#storestudyasync_1)(string, DicomWebContent, DicomWebRequestOptions?, CancellationToken) | Stores caller-provided DICOMweb content in a specified study. |
| [StoreStudyAsync](../../aspose.medical.dicom.web/dicomwebstudiesoperations/storestudyasync#storestudyasync_2)(string, IAsyncEnumerable&lt;DicomFile&gt;, DicomWebRequestOptions?, CancellationToken) | Streams asynchronously produced DICOM Part 10 instances into a specified study. |
| [StoreStudyAsync](../../aspose.medical.dicom.web/dicomwebstudiesoperations/storestudyasync#storestudyasync_3)(string, IEnumerable&lt;DicomFile&gt;, DicomWebRequestOptions?, CancellationToken) | Streams DICOM Part 10 instances from a synchronous sequence into a specified study. |

### See Also

* namespace [Aspose.Medical.Dicom.Web](../../aspose.medical.dicom.web)
* assembly [Aspose.Medical](../../)

<!-- DO NOT EDIT: generated by xmldocmd for Aspose.Medical.dll -->
