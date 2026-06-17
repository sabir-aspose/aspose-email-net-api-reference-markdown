---
title: "IAsyncEwsClient.FetchAppointmentAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "IAsyncEwsClient method. Fetch the specified appointment from server"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iasyncewsclient/fetchappointmentasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iasyncewsclient/fetchappointmentasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:57:05+00:00"
---
## IAsyncEwsClient.FetchAppointmentAsync method {#iasyncewsclientfetchappointmentasync-method}

Fetch the specified appointment from server.

```csharp
public Task<Appointment> FetchAppointmentAsync(string appointmentUri, string folderUri, 
    CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| appointmentUri | String | An uri of appointment to be fetched. |
| folderUri | String | An uri of appointments parent folder. |
| cancellationToken | CancellationToken | The cancellation token. |

### Return Value {#return-value}

A fetched [`Appointment`](../../../aspose.email.calendar/appointment/).

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *appointmentUri* is `null` or `empty`. |

### See Also {#see-also}

* class [Appointment](../../../aspose.email.calendar/appointment/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)
