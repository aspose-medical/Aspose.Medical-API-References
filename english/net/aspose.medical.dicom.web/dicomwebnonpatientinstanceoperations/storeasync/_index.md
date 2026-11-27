---
title: StoreAsync
second_title: Aspose.Medical for .NET API Reference
description: Stores one DICOM Part 10 instance in a non-patient instance category.
type: docs
weight: 30
url: /net/aspose.medical.dicom.web/dicomwebnonpatientinstanceoperations/storeasync/
---

## StoreAsync(string, DicomFile, DicomWebRequestOptions?, CancellationToken) {#storeasync}

Stores one DICOM Part 10 instance in a non-patient instance category.

```csharp
public ValueTask<DicomWebClientResult<StoreInstancesResult>> StoreAsync(string category, 
    DicomFile file, DicomWebRequestOptions? options = null, 
    CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| category | String | The standardized non-patient instance category name. |
| file | DicomFile | The instance to store. |
| options | DicomWebRequestOptions | Additional request headers and query parameters. |
| cancellationToken | CancellationToken | The token that cancels the request. |

### Return Value

The server response.

### Exceptions

| exception | condition |
| --- | --- |
| [DicomWebClientException](../../dicomwebclientexception) | The server returns an unsuccessful HTTP status. For HTTP 409, [`ResponseDataset`](../../dicomwebclientexception/responsedataset) contains the Store failure report when it can be parsed. |

### See Also

* class [DicomWebClientResult&lt;T&gt;](../../dicomwebclientresult-1)
* record [StoreInstancesResult](../../../aspose.medical.dicom.web.transactions/storeinstancesresult)
* class [DicomFile](../../../aspose.medical.dicom/dicomfile)
* class [DicomWebRequestOptions](../../dicomwebrequestoptions)
* class [DicomWebNonPatientInstanceOperations](../../dicomwebnonpatientinstanceoperations)
* namespace [Aspose.Medical.Dicom.Web](../../dicomwebnonpatientinstanceoperations)
* assembly [Aspose.Medical](../../../)

---

## StoreAsync(string, IEnumerable&lt;DicomFile&gt;, DicomWebRequestOptions?, CancellationToken) {#storeasync_3}

Streams DICOM Part 10 instances from a synchronous sequence into a non-patient instance category.

```csharp
public ValueTask<DicomWebClientResult<StoreInstancesResult>> StoreAsync(string category, 
    IEnumerable<DicomFile> files, DicomWebRequestOptions? options = null, 
    CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| category | String | The standardized non-patient instance category name. |
| files | IEnumerable`1 | The instances to store in enumeration order. |
| options | DicomWebRequestOptions | Additional request headers and query parameters. |
| cancellationToken | CancellationToken | The token that cancels the request. |

### Return Value

The server response.

### Exceptions

| exception | condition |
| --- | --- |
| [DicomWebClientException](../../dicomwebclientexception) | The server returns an unsuccessful HTTP status. For HTTP 409, [`ResponseDataset`](../../dicomwebclientexception/responsedataset) contains the Store failure report when it can be parsed. |

### See Also

* class [DicomWebClientResult&lt;T&gt;](../../dicomwebclientresult-1)
* record [StoreInstancesResult](../../../aspose.medical.dicom.web.transactions/storeinstancesresult)
* class [DicomFile](../../../aspose.medical.dicom/dicomfile)
* class [DicomWebRequestOptions](../../dicomwebrequestoptions)
* class [DicomWebNonPatientInstanceOperations](../../dicomwebnonpatientinstanceoperations)
* namespace [Aspose.Medical.Dicom.Web](../../dicomwebnonpatientinstanceoperations)
* assembly [Aspose.Medical](../../../)

---

## StoreAsync(string, IAsyncEnumerable&lt;DicomFile&gt;, DicomWebRequestOptions?, CancellationToken) {#storeasync_2}

Streams asynchronously produced DICOM Part 10 instances into a non-patient instance category.

```csharp
public ValueTask<DicomWebClientResult<StoreInstancesResult>> StoreAsync(string category, 
    IAsyncEnumerable<DicomFile> files, DicomWebRequestOptions? options = null, 
    CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| category | String | The standardized non-patient instance category name. |
| files | IAsyncEnumerable`1 | The instances to store in production order. |
| options | DicomWebRequestOptions | Additional request headers and query parameters. |
| cancellationToken | CancellationToken | The token that cancels the request and source enumeration. |

### Return Value

The server response.

### Exceptions

| exception | condition |
| --- | --- |
| [DicomWebClientException](../../dicomwebclientexception) | The server returns an unsuccessful HTTP status. For HTTP 409, [`ResponseDataset`](../../dicomwebclientexception/responsedataset) contains the Store failure report when it can be parsed. |

### See Also

* class [DicomWebClientResult&lt;T&gt;](../../dicomwebclientresult-1)
* record [StoreInstancesResult](../../../aspose.medical.dicom.web.transactions/storeinstancesresult)
* class [DicomFile](../../../aspose.medical.dicom/dicomfile)
* class [DicomWebRequestOptions](../../dicomwebrequestoptions)
* class [DicomWebNonPatientInstanceOperations](../../dicomwebnonpatientinstanceoperations)
* namespace [Aspose.Medical.Dicom.Web](../../dicomwebnonpatientinstanceoperations)
* assembly [Aspose.Medical](../../../)

---

## StoreAsync(string, DicomWebContent, DicomWebRequestOptions?, CancellationToken) {#storeasync_1}

Stores caller-provided DICOMweb content in a non-patient instance category.

```csharp
public ValueTask<DicomWebClientResult<StoreInstancesResult>> StoreAsync(string category, 
    DicomWebContent content, DicomWebRequestOptions? options = null, 
    CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| category | String | The standardized non-patient instance category name. |
| content | DicomWebContent | The request payload to store. |
| options | DicomWebRequestOptions | Additional request headers and query parameters. |
| cancellationToken | CancellationToken | The token that cancels the request. |

### Return Value

The server response.

### Exceptions

| exception | condition |
| --- | --- |
| [DicomWebClientException](../../dicomwebclientexception) | The server returns an unsuccessful HTTP status. For HTTP 409, [`ResponseDataset`](../../dicomwebclientexception/responsedataset) contains the Store failure report when it can be parsed. |

### See Also

* class [DicomWebClientResult&lt;T&gt;](../../dicomwebclientresult-1)
* record [StoreInstancesResult](../../../aspose.medical.dicom.web.transactions/storeinstancesresult)
* class [DicomWebContent](../../dicomwebcontent)
* class [DicomWebRequestOptions](../../dicomwebrequestoptions)
* class [DicomWebNonPatientInstanceOperations](../../dicomwebnonpatientinstanceoperations)
* namespace [Aspose.Medical.Dicom.Web](../../dicomwebnonpatientinstanceoperations)
* assembly [Aspose.Medical](../../../)

---

## StoreAsync(string, string, DicomFile, DicomWebRequestOptions?, CancellationToken) {#storeasync_4}

Stores one DICOM Part 10 instance at a specified UID in a non-patient instance category.

```csharp
public ValueTask<DicomWebClientResult<StoreInstancesResult>> StoreAsync(string category, 
    string instanceUid, DicomFile file, DicomWebRequestOptions? options = null, 
    CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| category | String | The standardized non-patient instance category name. |
| instanceUid | String | The UID assigned to the non-patient instance. |
| file | DicomFile | The instance to store. |
| options | DicomWebRequestOptions | Additional request headers and query parameters. |
| cancellationToken | CancellationToken | The token that cancels the request. |

### Return Value

The server response.

### Exceptions

| exception | condition |
| --- | --- |
| [DicomWebClientException](../../dicomwebclientexception) | The server returns an unsuccessful HTTP status. For HTTP 409, [`ResponseDataset`](../../dicomwebclientexception/responsedataset) contains the Store failure report when it can be parsed. |

### See Also

* class [DicomWebClientResult&lt;T&gt;](../../dicomwebclientresult-1)
* record [StoreInstancesResult](../../../aspose.medical.dicom.web.transactions/storeinstancesresult)
* class [DicomFile](../../../aspose.medical.dicom/dicomfile)
* class [DicomWebRequestOptions](../../dicomwebrequestoptions)
* class [DicomWebNonPatientInstanceOperations](../../dicomwebnonpatientinstanceoperations)
* namespace [Aspose.Medical.Dicom.Web](../../dicomwebnonpatientinstanceoperations)
* assembly [Aspose.Medical](../../../)

---

## StoreAsync(string, string, DicomWebContent, DicomWebRequestOptions?, CancellationToken) {#storeasync_5}

Stores caller-provided DICOMweb content at a specified non-patient instance UID.

```csharp
public ValueTask<DicomWebClientResult<StoreInstancesResult>> StoreAsync(string category, 
    string instanceUid, DicomWebContent content, DicomWebRequestOptions? options = null, 
    CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| category | String | The standardized non-patient instance category name. |
| instanceUid | String | The UID assigned to the non-patient instance. |
| content | DicomWebContent | The request payload to store. |
| options | DicomWebRequestOptions | Additional request headers and query parameters. |
| cancellationToken | CancellationToken | The token that cancels the request. |

### Return Value

The server response.

### Exceptions

| exception | condition |
| --- | --- |
| [DicomWebClientException](../../dicomwebclientexception) | The server returns an unsuccessful HTTP status. For HTTP 409, [`ResponseDataset`](../../dicomwebclientexception/responsedataset) contains the Store failure report when it can be parsed. |

### See Also

* class [DicomWebClientResult&lt;T&gt;](../../dicomwebclientresult-1)
* record [StoreInstancesResult](../../../aspose.medical.dicom.web.transactions/storeinstancesresult)
* class [DicomWebContent](../../dicomwebcontent)
* class [DicomWebRequestOptions](../../dicomwebrequestoptions)
* class [DicomWebNonPatientInstanceOperations](../../dicomwebnonpatientinstanceoperations)
* namespace [Aspose.Medical.Dicom.Web](../../dicomwebnonpatientinstanceoperations)
* assembly [Aspose.Medical](../../../)

<!-- DO NOT EDIT: generated by xmldocmd for Aspose.Medical.dll -->
