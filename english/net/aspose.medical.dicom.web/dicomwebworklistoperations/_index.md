---
title: DicomWebWorklistOperations
second_title: Aspose.Medical for .NET API Reference
description: Provides UPS-RS workitem subscription and notification operations.
type: docs
weight: 3630
url: /net/aspose.medical.dicom.web/dicomwebworklistoperations/
---

## DicomWebWorklistOperations class

Provides UPS-RS workitem, subscription, and notification operations.

```csharp
public sealed class DicomWebWorklistOperations
```

## Methods

| Name | Description |
| --- | --- |
| [ChangeStateAsync](../../aspose.medical.dicom.web/dicomwebworklistoperations/changestateasync#changestateasync)(string, Dataset, DicomWebRequestOptions?, CancellationToken) | Changes the state of a UPS workitem from a DICOM dataset. |
| [ChangeStateAsync](../../aspose.medical.dicom.web/dicomwebworklistoperations/changestateasync#changestateasync_1)(string, DicomWebContent, DicomWebRequestOptions?, CancellationToken) | Changes the state of a UPS workitem using caller-provided DICOMweb content. |
| [ChangeStateAsync](../../aspose.medical.dicom.web/dicomwebworklistoperations/changestateasync#changestateasync_2)(string, WorkitemState, string, CancellationToken) | Changes a UPS workitem to a standard state under the specified transaction UID. |
| [ConnectNotificationsAsync](../../aspose.medical.dicom.web/dicomwebworklistoperations/connectnotificationsasync)(string, Action&lt;ClientWebSocketOptions&gt;?, CancellationToken) | Opens a WebSocket connection for receiving UPS event reports. |
| [CreateAsync](../../aspose.medical.dicom.web/dicomwebworklistoperations/createasync#createasync)(Dataset, DicomWebRequestOptions?, CancellationToken) | Creates a UPS workitem from a DICOM dataset. |
| [CreateAsync](../../aspose.medical.dicom.web/dicomwebworklistoperations/createasync#createasync_1)(DicomWebContent, DicomWebRequestOptions?, CancellationToken) | Creates a UPS workitem from caller-provided DICOMweb content. |
| [RequestCancellationAsync](../../aspose.medical.dicom.web/dicomwebworklistoperations/requestcancellationasync#requestcancellationasync_2)(string, DicomWebRequestOptions?, CancellationToken) | Requests cancellation of a UPS workitem without additional cancellation attributes. |
| [RequestCancellationAsync](../../aspose.medical.dicom.web/dicomwebworklistoperations/requestcancellationasync#requestcancellationasync)(string, Dataset, DicomWebRequestOptions?, CancellationToken) | Requests cancellation of a UPS workitem using a DICOM dataset. |
| [RequestCancellationAsync](../../aspose.medical.dicom.web/dicomwebworklistoperations/requestcancellationasync#requestcancellationasync_1)(string, DicomWebContent, DicomWebRequestOptions?, CancellationToken) | Requests cancellation of a UPS workitem using caller-provided DICOMweb content. |
| [RequestCancellationAsync](../../aspose.medical.dicom.web/dicomwebworklistoperations/requestcancellationasync#requestcancellationasync_5)(string, string, DicomWebRequestOptions?, CancellationToken) | Requests cancellation of a UPS workitem without additional cancellation attributes. |
| [RequestCancellationAsync](../../aspose.medical.dicom.web/dicomwebworklistoperations/requestcancellationasync#requestcancellationasync_3)(string, string, Dataset, DicomWebRequestOptions?, CancellationToken) | Requests cancellation of a UPS workitem on behalf of a requesting Application Entity. |
| [RequestCancellationAsync](../../aspose.medical.dicom.web/dicomwebworklistoperations/requestcancellationasync#requestcancellationasync_4)(string, string, DicomWebContent, DicomWebRequestOptions?, CancellationToken) | Requests cancellation of a UPS workitem using caller-provided DICOMweb content. |
| [RetrieveAsync](../../aspose.medical.dicom.web/dicomwebworklistoperations/retrieveasync)(string, DicomWebRetrieveOptions?, CancellationToken) | Retrieves a UPS workitem. |
| [SearchAsync](../../aspose.medical.dicom.web/dicomwebworklistoperations/searchasync)(DicomWebSearchOptions, CancellationToken) | Searches UPS workitems using the supplied matching and result controls. |
| [SubscribeFilteredWorklistAsync](../../aspose.medical.dicom.web/dicomwebworklistoperations/subscribefilteredworklistasync)(string, DicomWebRequestOptions?, CancellationToken) | Subscribes a recipient to UPS workitems selected by query filters. |
| [SubscribeWorkitemAsync](../../aspose.medical.dicom.web/dicomwebworklistoperations/subscribeworkitemasync)(string, string, DicomWebRequestOptions?, CancellationToken) | Subscribes a recipient to event reports for one UPS workitem. |
| [SubscribeWorklistAsync](../../aspose.medical.dicom.web/dicomwebworklistoperations/subscribeworklistasync)(string, DicomWebRequestOptions?, CancellationToken) | Subscribes a recipient to the global UPS worklist. |
| [SuspendFilteredWorklistSubscriptionAsync](../../aspose.medical.dicom.web/dicomwebworklistoperations/suspendfilteredworklistsubscriptionasync)(string, DicomWebRequestOptions?, CancellationToken) | Suspends a subscriber's filtered UPS worklist subscription without removing subscriptions to individual workitems. |
| [SuspendWorklistSubscriptionAsync](../../aspose.medical.dicom.web/dicomwebworklistoperations/suspendworklistsubscriptionasync)(string, DicomWebRequestOptions?, CancellationToken) | Suspends a subscriber's global UPS worklist subscription without removing subscriptions to individual workitems. |
| [UnsubscribeFilteredWorklistAsync](../../aspose.medical.dicom.web/dicomwebworklistoperations/unsubscribefilteredworklistasync)(string, DicomWebRequestOptions?, CancellationToken) | Removes a recipient's filtered UPS worklist subscription. |
| [UnsubscribeWorkitemAsync](../../aspose.medical.dicom.web/dicomwebworklistoperations/unsubscribeworkitemasync)(string, string, DicomWebRequestOptions?, CancellationToken) | Removes a recipient's subscription to one UPS workitem. |
| [UnsubscribeWorklistAsync](../../aspose.medical.dicom.web/dicomwebworklistoperations/unsubscribeworklistasync)(string, DicomWebRequestOptions?, CancellationToken) | Removes a recipient's subscription to the global UPS worklist. |
| [UpdateAsync](../../aspose.medical.dicom.web/dicomwebworklistoperations/updateasync#updateasync)(string, Dataset, DicomWebRequestOptions?, CancellationToken) | Updates a UPS workitem from a DICOM dataset. |
| [UpdateAsync](../../aspose.medical.dicom.web/dicomwebworklistoperations/updateasync#updateasync_1)(string, DicomWebContent, DicomWebRequestOptions?, CancellationToken) | Updates a UPS workitem using caller-provided DICOMweb content. |
| [UpdateAsync](../../aspose.medical.dicom.web/dicomwebworklistoperations/updateasync#updateasync_2)(string, string, Dataset, DicomWebRequestOptions?, CancellationToken) | Updates a claimed UPS workitem under the specified transaction UID. |

### See Also

* namespace [Aspose.Medical.Dicom.Web](../../aspose.medical.dicom.web)
* assembly [Aspose.Medical](../../)

<!-- DO NOT EDIT: generated by xmldocmd for Aspose.Medical.dll -->
