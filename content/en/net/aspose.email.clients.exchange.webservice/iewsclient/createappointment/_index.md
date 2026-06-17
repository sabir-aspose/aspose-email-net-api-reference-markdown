---
title: "IEWSClient.CreateAppointment"
second_title: "Aspose.Email for .NET API Reference"
description: "IEWSClient method. Creates appointment"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iewsclient/createappointment/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iewsclient/createappointment/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:58:06+00:00"
---
## CreateAppointment(Appointment) {#createappointment}

Creates appointment.

```csharp
public string CreateAppointment(Appointment appointment)
```

| Parameter | Type | Description |
| --- | --- | --- |
| appointment | Appointment | Calendar appointment. |

### Return Value {#return-value}

Returns appointment UID

### See Also {#see-also}

* class [Appointment](../../../aspose.email.calendar/appointment/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## CreateAppointment(Appointment, string) {#createappointment_1}

Creates appointment.

```csharp
public string CreateAppointment(Appointment appointment, string folderUri)
```

| Parameter | Type | Description |
| --- | --- | --- |
| appointment | Appointment | Calendar appointment. |
| folderUri | String | An uri of appointments parent folder. |

### Return Value {#return-value-1}

Returns appointment UID

### See Also {#see-also-1}

* class [Appointment](../../../aspose.email.calendar/appointment/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## CreateAppointment(MapiCalendar, string, bool) {#createappointment_2}

Creates appointment.

```csharp
public string CreateAppointment(MapiCalendar appointment, string folderUri, 
    bool suppressInvitations)
```

| Parameter | Type | Description |
| --- | --- | --- |
| appointment | MapiCalendar | Calendar appointment. |
| folderUri | String | An uri of appointments parent folder. |
| suppressInvitations | Boolean | If true, invitations won’t be sent to attendees. |

### Return Value {#return-value-2}

Returns PidLidGlobalObjectId as base64 string

### See Also {#see-also-2}

* class [MapiCalendar](../../../aspose.email.mapi/mapicalendar/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)
