---
title: "IAsyncEwsClient.ListAppointmentsByPageAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "IAsyncEwsClient method. Retrieves page with appointments for specified calendar folder"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iasyncewsclient/listappointmentsbypageasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iasyncewsclient/listappointmentsbypageasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:57:23+00:00"
---
## IAsyncEwsClient.ListAppointmentsByPageAsync method {#iasyncewsclientlistappointmentsbypageasync-method}

Retrieves page with appointments for specified calendar folder

```csharp
public Task<AppointmentPageInfo> ListAppointmentsByPageAsync(string folderUri, MailQuery query, 
    int itemsPerPage, int itemOffset, CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| folderUri | String | A folder to search appointments in. |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) that represents appointments search criteria. |
| itemsPerPage | Int32 | A number of items in page |
| itemOffset | Int32 | An offset of next item in view |
| cancellationToken | CancellationToken | The cancellation token. |

### Return Value {#return-value}

Returns page with appointments

### See Also {#see-also}

* class [AppointmentPageInfo](../../../aspose.email.clients.exchange/appointmentpageinfo/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)
