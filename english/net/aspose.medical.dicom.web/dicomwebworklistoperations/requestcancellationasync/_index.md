---
title: RequestCancellationAsync
second_title: Aspose.Medical for .NET API Reference
description: Requests cancellation of a UPS workitem using a DICOM dataset.
type: docs
weight: 40
url: /net/aspose.medical.dicom.web/dicomwebworklistoperations/requestcancellationasync/
---

## RequestCancellationAsync(string, Dataset, DicomWebRequestOptions?, CancellationToken) {#requestcancellationasync}

Requests cancellation of a UPS workitem using a DICOM dataset.

```csharp
public ValueTask<DicomWebClientResult<RequestWorkitemCancellationResult>> RequestCancellationAsync(
    string workitemUid, Dataset cancellation, DicomWebRequestOptions? options = null, 
    CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| workitemUid | String | The SOP Instance UID of the workitem. |
| cancellation | Dataset | The cancellation request attributes. |
| options | DicomWebRequestOptions | Additional request headers and query parameters. |
| cancellationToken | CancellationToken | The token that cancels the request. |

### Return Value

The server response describing the cancellation-request result.

### See Also

* class [DicomWebClientResult&lt;T&gt;](../../dicomwebclientresult-1)
* record [RequestWorkitemCancellationResult](../../../aspose.medical.dicom.web.transactions/requestworkitemcancellationresult)
* class [Dataset](../../../aspose.medical.dicom/dataset)
* class [DicomWebRequestOptions](../../dicomwebrequestoptions)
* class [DicomWebWorklistOperations](../../dicomwebworklistoperations)
* namespace [Aspose.Medical.Dicom.Web](../../dicomwebworklistoperations)
* assembly [Aspose.Medical](../../../)

---

## RequestCancellationAsync(string, string, Dataset, DicomWebRequestOptions?, CancellationToken) {#requestcancellationasync_3}

Requests cancellation of a UPS workitem on behalf of a requesting Application Entity.

```csharp
public ValueTask<DicomWebClientResult<RequestWorkitemCancellationResult>> RequestCancellationAsync(
    string workitemUid, string requester, Dataset cancellation, 
    DicomWebRequestOptions? options = null, CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| workitemUid | String | The SOP Instance UID of the workitem. |
| requester | String | The AE Title requesting cancellation. |
| cancellation | Dataset | The cancellation request attributes. |
| options | DicomWebRequestOptions | Additional request headers and query parameters. |
| cancellationToken | CancellationToken | The token that cancels the request. |

### Return Value

The server response describing the cancellation-request result.

### See Also

* class [DicomWebClientResult&lt;T&gt;](../../dicomwebclientresult-1)
* record [RequestWorkitemCancellationResult](../../../aspose.medical.dicom.web.transactions/requestworkitemcancellationresult)
* class [Dataset](../../../aspose.medical.dicom/dataset)
* class [DicomWebRequestOptions](../../dicomwebrequestoptions)
* class [DicomWebWorklistOperations](../../dicomwebworklistoperations)
* namespace [Aspose.Medical.Dicom.Web](../../dicomwebworklistoperations)
* assembly [Aspose.Medical](../../../)

---

## RequestCancellationAsync(string, DicomWebRequestOptions?, CancellationToken) {#requestcancellationasync_2}

Requests cancellation of a UPS workitem without additional cancellation attributes.

```csharp
public ValueTask<DicomWebClientResult<RequestWorkitemCancellationResult>> RequestCancellationAsync(
    string workitemUid, DicomWebRequestOptions? options = null, 
    CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| workitemUid | String | The SOP Instance UID of the workitem. |
| options | DicomWebRequestOptions | Additional request headers and query parameters. |
| cancellationToken | CancellationToken | The token that cancels the request. |

### Return Value

The server response describing the cancellation-request result.

### See Also

* class [DicomWebClientResult&lt;T&gt;](../../dicomwebclientresult-1)
* record [RequestWorkitemCancellationResult](../../../aspose.medical.dicom.web.transactions/requestworkitemcancellationresult)
* class [DicomWebRequestOptions](../../dicomwebrequestoptions)
* class [DicomWebWorklistOperations](../../dicomwebworklistoperations)
* namespace [Aspose.Medical.Dicom.Web](../../dicomwebworklistoperations)
* assembly [Aspose.Medical](../../../)

---

## RequestCancellationAsync(string, string, DicomWebRequestOptions?, CancellationToken) {#requestcancellationasync_5}

Requests cancellation of a UPS workitem without additional cancellation attributes.

```csharp
public ValueTask<DicomWebClientResult<RequestWorkitemCancellationResult>> RequestCancellationAsync(
    string workitemUid, string requester, DicomWebRequestOptions? options = null, 
    CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| workitemUid | String | The SOP Instance UID of the workitem. |
| requester | String | The AE Title requesting cancellation. |
| options | DicomWebRequestOptions | Additional request headers and query parameters. |
| cancellationToken | CancellationToken | The token that cancels the request. |

### Return Value

The server response describing the cancellation-request result.

### See Also

* class [DicomWebClientResult&lt;T&gt;](../../dicomwebclientresult-1)
* record [RequestWorkitemCancellationResult](../../../aspose.medical.dicom.web.transactions/requestworkitemcancellationresult)
* class [DicomWebRequestOptions](../../dicomwebrequestoptions)
* class [DicomWebWorklistOperations](../../dicomwebworklistoperations)
* namespace [Aspose.Medical.Dicom.Web](../../dicomwebworklistoperations)
* assembly [Aspose.Medical](../../../)

---

## RequestCancellationAsync(string, DicomWebContent, DicomWebRequestOptions?, CancellationToken) {#requestcancellationasync_1}

Requests cancellation of a UPS workitem using caller-provided DICOMweb content.

```csharp
public ValueTask<DicomWebClientResult<RequestWorkitemCancellationResult>> RequestCancellationAsync(
    string workitemUid, DicomWebContent content, DicomWebRequestOptions? options = null, 
    CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| workitemUid | String | The SOP Instance UID of the workitem. |
| content | DicomWebContent | The cancellation request payload. |
| options | DicomWebRequestOptions | Additional request headers and query parameters. |
| cancellationToken | CancellationToken | The token that cancels the request. |

### Return Value

The server response describing the cancellation-request result.

### See Also

* class [DicomWebClientResult&lt;T&gt;](../../dicomwebclientresult-1)
* record [RequestWorkitemCancellationResult](../../../aspose.medical.dicom.web.transactions/requestworkitemcancellationresult)
* class [DicomWebContent](../../dicomwebcontent)
* class [DicomWebRequestOptions](../../dicomwebrequestoptions)
* class [DicomWebWorklistOperations](../../dicomwebworklistoperations)
* namespace [Aspose.Medical.Dicom.Web](../../dicomwebworklistoperations)
* assembly [Aspose.Medical](../../../)

---

## RequestCancellationAsync(string, string, DicomWebContent, DicomWebRequestOptions?, CancellationToken) {#requestcancellationasync_4}

Requests cancellation of a UPS workitem using caller-provided DICOMweb content.

```csharp
public ValueTask<DicomWebClientResult<RequestWorkitemCancellationResult>> RequestCancellationAsync(
    string workitemUid, string requester, DicomWebContent content, 
    DicomWebRequestOptions? options = null, CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| workitemUid | String | The SOP Instance UID of the workitem. |
| requester | String | The AE Title requesting cancellation. |
| content | DicomWebContent | The cancellation request payload. |
| options | DicomWebRequestOptions | Additional request headers and query parameters. |
| cancellationToken | CancellationToken | The token that cancels the request. |

### Return Value

The server response describing the cancellation-request result.

### See Also

* class [DicomWebClientResult&lt;T&gt;](../../dicomwebclientresult-1)
* record [RequestWorkitemCancellationResult](../../../aspose.medical.dicom.web.transactions/requestworkitemcancellationresult)
* class [DicomWebContent](../../dicomwebcontent)
* class [DicomWebRequestOptions](../../dicomwebrequestoptions)
* class [DicomWebWorklistOperations](../../dicomwebworklistoperations)
* namespace [Aspose.Medical.Dicom.Web](../../dicomwebworklistoperations)
* assembly [Aspose.Medical](../../../)

<!-- DO NOT EDIT: generated by xmldocmd for Aspose.Medical.dll -->
