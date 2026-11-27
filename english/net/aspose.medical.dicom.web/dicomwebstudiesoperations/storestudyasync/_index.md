---
title: StoreStudyAsync
second_title: Aspose.Medical for .NET API Reference
description: Stores one DICOM Part 10 instance in a specified study.
type: docs
weight: 350
url: /net/aspose.medical.dicom.web/dicomwebstudiesoperations/storestudyasync/
---

## StoreStudyAsync(string, DicomFile, DicomWebRequestOptions?, CancellationToken) {#storestudyasync}

Stores one DICOM Part 10 instance in a specified study.

```csharp
public ValueTask<DicomWebClientResult<StoreInstancesResult>> StoreStudyAsync(
    string studyInstanceUid, DicomFile file, DicomWebRequestOptions? options = null, 
    CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| studyInstanceUid | String | The Study Instance UID of the target study. |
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

## StoreStudyAsync(string, IEnumerable&lt;DicomFile&gt;, DicomWebRequestOptions?, CancellationToken) {#storestudyasync_3}

Streams DICOM Part 10 instances from a synchronous sequence into a specified study.

```csharp
public ValueTask<DicomWebClientResult<StoreInstancesResult>> StoreStudyAsync(
    string studyInstanceUid, IEnumerable<DicomFile> files, DicomWebRequestOptions? options = null, 
    CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| studyInstanceUid | String | The Study Instance UID of the target study. |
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

## StoreStudyAsync(string, IAsyncEnumerable&lt;DicomFile&gt;, DicomWebRequestOptions?, CancellationToken) {#storestudyasync_2}

Streams asynchronously produced DICOM Part 10 instances into a specified study.

```csharp
public ValueTask<DicomWebClientResult<StoreInstancesResult>> StoreStudyAsync(
    string studyInstanceUid, IAsyncEnumerable<DicomFile> files, 
    DicomWebRequestOptions? options = null, CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| studyInstanceUid | String | The Study Instance UID of the target study. |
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

## StoreStudyAsync(string, DicomWebContent, DicomWebRequestOptions?, CancellationToken) {#storestudyasync_1}

Stores caller-provided DICOMweb content in a specified study.

```csharp
public ValueTask<DicomWebClientResult<StoreInstancesResult>> StoreStudyAsync(
    string studyInstanceUid, DicomWebContent content, DicomWebRequestOptions? options = null, 
    CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| studyInstanceUid | String | The Study Instance UID of the target study. |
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
