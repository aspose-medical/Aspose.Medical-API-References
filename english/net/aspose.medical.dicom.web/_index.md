---
title: Aspose.Medical.Dicom.Web
second_title: Aspose.Medical for .NET API Reference
description: 
type: docs
weight: 350
url: /net/aspose.medical.dicom.web/
---



## Classes

| Class | Description |
| --- | --- |
| [DicomWebApplication](./dicomwebapplication) | Resolves, dispatches, and formats DICOMweb requests without owning an HTTP listener. |
| [DicomWebApplicationBuilder](./dicomwebapplicationbuilder) | Configures an HTTP-host-neutral DICOMweb application before it is built. |
| [DicomWebApplicationResult](./dicomwebapplicationresult) | Distinguishes an HTTP response from a UPS notification session that the host must expose over WebSocket. |
| [DicomWebCapabilities](./dicomwebcapabilities) | Generates WADL XML and its standard JSON representation from the immutable application route snapshot. |
| [DicomWebCapabilitiesOperations](./dicomwebcapabilitiesoperations) | Provides operations for retrieving DICOMweb service capabilities. |
| [DicomWebClient](./dicomwebclient) | Sends standard DICOMweb transactions through an application-configured HttpClient. |
| [DicomWebClientException](./dicomwebclientexception) | Reports an unsuccessful typed DICOMweb operation with its HTTP response and captured error payload. |
| [DicomWebClientOptions](./dicomwebclientoptions) | Configures URI resolution and inbound limits for a DICOMweb user agent. |
| [DicomWebClientRequest](./dicomwebclientrequest) | Describes one outbound standard DICOMweb transaction before URI expansion and HTTP serialization. |
| [DicomWebClientResponse](./dicomwebclientresponse) | Owns an HTTP response and exposes its streamed DICOMweb payload until disposed. |
| [DicomWebClientResult](./dicomwebclientresult) | Contains the HTTP outcome of a completed DICOMweb operation whose response body has been consumed. |
| [DicomWebClientResult&lt;T&gt;](./dicomwebclientresult-1) | Contains a materialized semantic value and the HTTP outcome that produced it. |
| [DicomWebClientStream&lt;T&gt;](./dicomwebclientstream-1) | Owns a streamed DICOMweb response and exposes its semantic items as a single asynchronous sequence. |
| [DicomWebContent](./dicomwebcontent) | Represents an asynchronously written HTTP payload and its media type. |
| [DicomWebContentWriter](./dicomwebcontentwriter) | Writes a DICOMweb payload to transport-owned pipe memory. |
| [DicomWebException](./dicomwebexception) | Represents a request failure that maps to a specific HTTP status without terminating the host. |
| [DicomWebHeaders](./dicomwebheaders) | Provides a case-insensitive, read-only view of HTTP header fields and their ordered values. |
| [DicomWebMediaTypes](./dicomwebmediatypes) | Defines media types assigned to DICOMweb representations. |
| [DicomWebModalityPerformedProcedureStepOperations](./dicomwebmodalityperformedprocedurestepoperations) | Provides modality performed procedure step operations. |
| [DicomWebModalityWorklistOperations](./dicomwebmodalityworklistoperations) | Provides modality scheduled procedure step search operations. |
| [DicomWebNonPatientInstanceOperations](./dicomwebnonpatientinstanceoperations) | Provides operations for non-patient DICOM instances. |
| [DicomWebNotificationConnection](./dicomwebnotificationconnection) | Receives ordered UPS event reports from a standard DICOMweb notification WebSocket. |
| [DicomWebNotificationSession](./dicomwebnotificationsession) | Represents an application-approved UPS notification session. |
| [DicomWebPayloadReader](./dicomwebpayloadreader) | Reads DICOMweb payload representations from a forward-only byte pipe. |
| [DicomWebQueryParameters](./dicomwebqueryparameters) | Preserves the ordered, repeated, and valueless parameters in a DICOMweb query component. |
| [DicomWebRenderingParameters](./dicomwebrenderingparameters) | Provides validated access to common rendered, thumbnail, MPR, and 3D-volume query parameters. |
| [DicomWebRenderOptions](./dicomwebrenderoptions) | Configures rendering parameters and representation negotiation for rendered DICOMweb resources. |
| [DicomWebRequest](./dicomwebrequest) | Represents one inbound DICOMweb HTTP transaction after host-level transport processing. |
| [DicomWebRequest&lt;TTransaction&gt;](./dicomwebrequest-1) | Carries a resolved DICOMweb request over the Communication route for one standard transaction. |
| [DicomWebRequestOptions](./dicomwebrequestoptions) | Configures query parameters and headers for a DICOMweb operation. |
| [DicomWebResponse](./dicomwebresponse) | Represents the HTTP response produced for one DICOMweb request. |
| [DicomWebRetrieveOptions](./dicomwebretrieveoptions) | Configures representation negotiation and query parameters for a DICOMweb retrieve operation. |
| [DicomWebRoute](./dicomwebroute) | Describes the HTTP method, URI template, media types, and service identity of a DICOMweb transaction. |
| [DicomWebRouteCatalog](./dicomwebroutecatalog) | Provides the complete standard route inventory used by the DICOMweb client, dispatcher, and capabilities response. |
| [DicomWebSearchOptions](./dicomwebsearchoptions) | Configures common DICOMweb search controls, matching keys, and response negotiation. |
| [DicomWebSearchQuery](./dicomwebsearchquery) | Normalizes common QIDO-RS, UPS-RS, NPI-RS, and MWL-RS search controls while preserving DICOM match keys. |
| [DicomWebStorageCommitmentOperations](./dicomwebstoragecommitmentoperations) | Provides RESTful storage commitment operations. |
| [DicomWebStudiesOperations](./dicomwebstudiesoperations) | Provides QIDO-RS, WADO-RS, and STOW-RS operations for study resources. |
| [DicomWebTransaction](./dicomwebtransaction) | Identifies a standard DICOMweb transaction and supplies its typed dispatch contract. |
| [DicomWebTransaction&lt;TTransaction&gt;](./dicomwebtransaction-1) | Defines the exact Communication request route for a standard DICOMweb transaction. |
| [DicomWebUriOperations](./dicomweburioperations) | Provides WADO-URI retrieve operations. |
| [DicomWebWorklistEventPublisher](./dicomwebworklisteventpublisher) | Publishes UPS SCP lifecycle events while leaving recipient persistence and delivery to the subscription provider. |
| [DicomWebWorklistOperations](./dicomwebworklistoperations) | Provides UPS-RS workitem, subscription, and notification operations. |
## Enumeration

| Enumeration | Description |
| --- | --- |
| [DicomWebPathEncoding](./dicomwebpathencoding) | Specifies whether percent sequences in a resource path represent escapes or literal text. |
| [DicomWebService](./dicomwebservice) | Identifies a service family defined by DICOM PS3.18. |

<!-- DO NOT EDIT: generated by xmldocmd for Aspose.Medical.dll -->
