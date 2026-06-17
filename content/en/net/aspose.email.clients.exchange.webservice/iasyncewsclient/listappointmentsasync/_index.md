---
title: "IAsyncEwsClient.ListAppointmentsAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "IAsyncEwsClient method. Retrieves list of appointments for specified calendar folder"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iasyncewsclient/listappointmentsasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iasyncewsclient/listappointmentsasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:57:22+00:00"
---
## IAsyncEwsClient.ListAppointmentsAsync method {#iasyncewsclientlistappointmentsasync-method}

Retrieves list of appointments for specified calendar folder

```csharp
public Task<Appointment[]> ListAppointmentsAsync(string folderUri, MailQuery query, bool recursive, 
    CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| folderUri | String | A folder to search appointments in. |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) that represents appointments search criteria. |
| recursive | Boolean | Indicates whether recursive listing or not. |
| cancellationToken | CancellationToken | The cancellation token. |

### Return Value {#return-value}

Returns array of appointments

### See Also {#see-also}

* class [Appointment](../../../aspose.email.calendar/appointment/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)
