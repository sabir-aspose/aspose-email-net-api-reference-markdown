---
title: "IEWSClient.FetchAppointment"
second_title: "Aspose.Email for .NET API Reference"
description: "IEWSClient method. Fetch the specified appointment from server"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iewsclient/fetchappointment/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iewsclient/fetchappointment/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:58:34+00:00"
---
## FetchAppointment(string) {#fetchappointment}

Fetch the specified appointment from server.

```csharp
public Appointment FetchAppointment(string appointmentUri)
```

| Parameter | Type | Description |
| --- | --- | --- |
| appointmentUri | String | An uri of appointment to be fetched. |

### Return Value {#return-value}

A fetched [`Appointment`](../../../aspose.email.calendar/appointment/).

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *appointmentUri* is `null` or `empty`. |

### See Also {#see-also}

* class [Appointment](../../../aspose.email.calendar/appointment/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## FetchAppointment(string, string) {#fetchappointment_1}

Fetch the specified appointment from server.

```csharp
public Appointment FetchAppointment(string appointmentUri, string folderUri)
```

| Parameter | Type | Description |
| --- | --- | --- |
| appointmentUri | String | An uri of appointment to be fetched. |
| folderUri | String | An uri of appointments parent folder. |

### Return Value {#return-value-1}

A fetched [`Appointment`](../../../aspose.email.calendar/appointment/).

### Exceptions {#exceptions-1}

| exception | condition |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *appointmentUri* is `null` or `empty`. |

### See Also {#see-also-1}

* class [Appointment](../../../aspose.email.calendar/appointment/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)
