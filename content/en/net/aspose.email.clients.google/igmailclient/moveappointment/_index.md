---
title: "IGmailClient.MoveAppointment"
second_title: "Aspose.Email for .NET API Reference"
description: "IGmailClient method. Moves an appointment to another calendar"
type: docs
url: "/net/aspose.email.clients.google/igmailclient/moveappointment/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.google/igmailclient/moveappointment/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:07:35+00:00"
---
## MoveAppointment(string, string, string) {#moveappointment}

Moves an appointment to another calendar.

```csharp
public Appointment MoveAppointment(string sourceCalendarId, string destinationCalendarId, 
    string appointmentId)
```

| Parameter | Type | Description |
| --- | --- | --- |
| sourceCalendarId | String | Identifier of source calendar. |
| destinationCalendarId | String | Identifier of destination calendar. |
| appointmentId | String | Appointment identifier. |

### Return Value {#return-value}

Returns moved appointment.

### See Also {#see-also}

* class [Appointment](../../../aspose.email.calendar/appointment/)
* interface [IGmailClient](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclient/)
* assembly [Aspose.Email](../../../)

---

## MoveAppointment(string, string, string, bool) {#moveappointment_1}

Moves an appointment to another calendar.

```csharp
public Appointment MoveAppointment(string sourceCalendarId, string destinationCalendarId, 
    string appointmentId, bool sendNotifications)
```

| Parameter | Type | Description |
| --- | --- | --- |
| sourceCalendarId | String | Identifier of source calendar. |
| destinationCalendarId | String | Identifier of destination calendar. |
| appointmentId | String | Appointment identifier. |
| sendNotifications | Boolean | Specifies whether notification should be sent. |

### Return Value {#return-value-1}

Returns moved appointment.

### See Also {#see-also-1}

* class [Appointment](../../../aspose.email.calendar/appointment/)
* interface [IGmailClient](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclient/)
* assembly [Aspose.Email](../../../)
