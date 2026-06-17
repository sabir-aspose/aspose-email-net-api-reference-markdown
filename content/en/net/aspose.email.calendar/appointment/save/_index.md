---
title: "Appointment.Save"
second_title: "Aspose.Email for .NET API Reference"
description: "Appointment method. Saves appointment to the file with iCalendar format using te default save options"
type: docs
url: "/net/aspose.email.calendar/appointment/save/"
source_url: "https://reference.aspose.com/email/net/aspose.email.calendar/appointment/save/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:48:40+00:00"
---
## Save(string) {#save_3}

Saves appointment to the file with iCalendar format using te default save options

```csharp
public void Save(string filePath)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String | A file path |

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| ArgumentOutOfRangeException | *filePath* is `null` or `empty` |

### See Also {#see-also}

* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)

---

## Save(string, AppointmentSaveFormat) {#save_4}

Saves appointment to the file with specified format using te default save options

```csharp
public void Save(string filePath, AppointmentSaveFormat saveFormat)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String | A file path |
| saveFormat | AppointmentSaveFormat | A save format |

### Exceptions {#exceptions-1}

| exception | condition |
| --- | --- |
| ArgumentOutOfRangeException | *filePath* is `null` or `empty` |
| NotSupportedException | The specified save options are not supported |

### See Also {#see-also-1}

* enum [AppointmentSaveFormat](../../appointmentsaveformat/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)

---

## Save(string, AppointmentSaveOptions) {#save_5}

Saves appointment to the file with specified save options

```csharp
public void Save(string filePath, AppointmentSaveOptions saveOptions)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String | A file path |
| saveOptions | AppointmentSaveOptions | A save options |

### Exceptions {#exceptions-2}

| exception | condition |
| --- | --- |
| ArgumentOutOfRangeException | *filePath* is `null` or `empty` |
| ArgumentNullException | *saveOptions* is `null` |
| NotSupportedException | The specified save options are not supported |

### See Also {#see-also-2}

* class [AppointmentSaveOptions](../../appointmentsaveoptions/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream) {#save}

Saves appointment to the file with iCalendar format using te default save options

```csharp
public void Save(Stream stream)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | Stream | A stream to save to |

### Exceptions {#exceptions-3}

| exception | condition |
| --- | --- |
| ArgumentNullException | *stream* is `null` |
| NotSupportedException | stream does not support writing |

### See Also {#see-also-3}

* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream, AppointmentSaveFormat) {#save_1}

Saves appointment to the stream with specified format using te default save options

```csharp
public void Save(Stream stream, AppointmentSaveFormat saveFormat)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | Stream | A stream to save to |
| saveFormat | AppointmentSaveFormat | A save format |

### Exceptions {#exceptions-4}

| exception | condition |
| --- | --- |
| ArgumentNullException | *stream* is `null` |
| NotSupportedException | The specified save options are not supported |
| NotSupportedException | stream does not support writing |

### See Also {#see-also-4}

* enum [AppointmentSaveFormat](../../appointmentsaveformat/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream, AppointmentSaveOptions) {#save_2}

Saves appointment to the stream with specified save options

```csharp
public void Save(Stream stream, AppointmentSaveOptions saveOptions)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | Stream | A stream to save to |
| saveOptions | AppointmentSaveOptions | A save options |

### Exceptions {#exceptions-5}

| exception | condition |
| --- | --- |
| ArgumentNullException | *saveOptions* or *stream* is `null` |
| NotSupportedException | the specified save options are not supported |
| NotSupportedException | stream does not support writing |

### See Also {#see-also-5}

* class [AppointmentSaveOptions](../../appointmentsaveoptions/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)
