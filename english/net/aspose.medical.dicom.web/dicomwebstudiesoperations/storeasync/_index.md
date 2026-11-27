---
title: StoreAsync
second_title: Aspose.Medical for .NET API Reference
description: Stores one DICOM Part 10 instance without constraining the target study.
type: docs
weight: 340
url: /net/aspose.medical.dicom.web/dicomwebstudiesoperations/storeasync/
---

## StoreAsync(DicomFile, DicomWebRequestOptions?, CancellationToken) {#storeasync}

Stores one DICOM Part 10 instance without constraining the target study.

```csharp
public ValueTask<DicomWebClientResult<StoreInstancesResult>> StoreAsync(DicomFile file, 
    DicomWebRequestOptions? options = null, CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| file | DicomFile | The instance to store. |
| options | DicomWebRequestOptions | Additional request headers and query parameters. |
| cancellationToken | CancellationToken | The token that cancels the request. |

### Return Value

The server response describing the storage result.

### Exceptions

| exception | condition |
| --- | --- |
| [DicomWebClientException](../../dicomwebclientexception) | The server returns an unsuccessful HTTP status. For HTTP 409, [`ResponseDataset`](../../dicomwebclientexception/responsedataset) contains the Store failure report when it can be parsed. |

### See Also

* class [DicomWebClientResult&lt;T&gt;](../../dicomwebclientresult-1)
* record [StoreInstancesResult](../../../aspose.medical.dicom.web.transactions/storeinstancesresult)
* class [DicomFile](../../../aspose.medical.dicom/dicomfile)
* class [DicomWebRequestOptions](../../dicomwebrequestoptions)
* class [DicomWebStudiesOperations](../../dicomwebstudiesoperations)
* namespace [Aspose.Medical.Dicom.Web](../../dicomwebstudiesoperations)
* assembly [Aspose.Medical](../../../)

---

## StoreAsync(IEnumerable&lt;DicomFile&gt;, DicomWebRequestOptions?, CancellationToken) {#storeasync_3}

Streams DICOM Part 10 instances from a synchronous sequence without constraining the target study.

```csharp
public ValueTask<DicomWebClientResult<StoreInstancesResult>> StoreAsync(
    IEnumerable<DicomFile> files, DicomWebRequestOptions? options = null, 
    CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| files | IEnumerable`1 | The instances to store in enumeration order. |
| options | DicomWebRequestOptions | Additional request headers and query parameters. |
| cancellationToken | CancellationToken | The token that cancels the request. |

### Return Value

The server response describing the storage result.

### Exceptions

| exception | condition |
| --- | --- |
| [DicomWebClientException](../../dicomwebclientexception) | The server returns an unsuccessful HTTP status. For HTTP 409, [`ResponseDataset`](../../dicomwebclientexception/responsedataset) contains the Store failure report when it can be parsed. |

### See Also

* class [DicomWebClientResult&lt;T&gt;](../../dicomwebclientresult-1)
* record [StoreInstancesResult](../../../aspose.medical.dicom.web.transactions/storeinstancesresult)
* class [DicomFile](../../../aspose.medical.dicom/dicomfile)
* class [DicomWebRequestOptions](../../dicomwebrequestoptions)
* class [DicomWebStudiesOperations](../../dicomwebstudiesoperations)
* namespace [Aspose.Medical.Dicom.Web](../../dicomwebstudiesoperations)
* assembly [Aspose.Medical](../../../)

---

## StoreAsync(IAsyncEnumerable&lt;DicomFile&gt;, DicomWebRequestOptions?, CancellationToken) {#storeasync_2}

Streams asynchronously produced DICOM Part 10 instances without constraining the target study.

```csharp
public ValueTask<DicomWebClientResult<StoreInstancesResult>> StoreAsync(
    IAsyncEnumerable<DicomFile> files, DicomWebRequestOptions? options = null, 
    CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| files | IAsyncEnumerable`1 | The instances to store in production order. |
| options | DicomWebRequestOptions | Additional request headers and query parameters. |
| cancellationToken | CancellationToken | The token that cancels the request and source enumeration. |

### Return Value

The server response describing the storage result.

### Exceptions

| exception | condition |
| --- | --- |
| [DicomWebClientException](../../dicomwebclientexception) | The server returns an unsuccessful HTTP status. For HTTP 409, [`ResponseDataset`](../../dicomwebclientexception/responsedataset) contains the Store failure report when it can be parsed. |

### See Also

* class [DicomWebClientResult&lt;T&gt;](../../dicomwebclientresult-1)
* record [StoreInstancesResult](../../../aspose.medical.dicom.web.transactions/storeinstancesresult)
* class [DicomFile](../../../aspose.medical.dicom/dicomfile)
* class [DicomWebRequestOptions](../../dicomwebrequestoptions)
* class [DicomWebStudiesOperations](../../dicomwebstudiesoperations)
* namespace [Aspose.Medical.Dicom.Web](../../dicomwebstudiesoperations)
* assembly [Aspose.Medical](../../../)

---

## StoreAsync(DicomWebContent, DicomWebRequestOptions?, CancellationToken) {#storeasync_1}

Stores caller-provided DICOMweb content without constraining the target study.

```csharp
public ValueTask<DicomWebClientResult<StoreInstancesResult>> StoreAsync(DicomWebContent content, 
    DicomWebRequestOptions? options = null, CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| content | DicomWebContent | The request payload to store. |
| options | DicomWebRequestOptions | Additional request headers and query parameters. |
| cancellationToken | CancellationToken | The token that cancels the request. |

### Return Value

The server response describing the storage result.

### Exceptions

| exception | condition |
| --- | --- |
| [DicomWebClientException](../../dicomwebclientexception) | The server returns an unsuccessful HTTP status. For HTTP 409, [`ResponseDataset`](../../dicomwebclientexception/responsedataset) contains the Store failure report when it can be parsed. |

### See Also

* class [DicomWebClientResult&lt;T&gt;](../../dicomwebclientresult-1)
* record [StoreInstancesResult](../../../aspose.medical.dicom.web.transactions/storeinstancesresult)
* class [DicomWebContent](../../dicomwebcontent)
* class [DicomWebRequestOptions](../../dicomwebrequestoptions)
* class [DicomWebStudiesOperations](../../dicomwebstudiesoperations)
* namespace [Aspose.Medical.Dicom.Web](../../dicomwebstudiesoperations)
* assembly [Aspose.Medical](../../../)

<!-- DO NOT EDIT: generated by xmldocmd for Aspose.Medical.dll -->
