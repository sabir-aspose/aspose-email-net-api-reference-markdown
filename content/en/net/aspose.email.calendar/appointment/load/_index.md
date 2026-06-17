---
title: "Appointment.Load"
second_title: "Aspose.Email for .NET API Reference"
description: "Appointment method. Loads Appointment from the file. Supported file formats iCalendar"
type: docs
url: "/net/aspose.email.calendar/appointment/load/"
source_url: "https://reference.aspose.com/email/net/aspose.email.calendar/appointment/load/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:48:31+00:00"
---
## Load(string) {#load_3}

Loads [`Appointment`](../) from the file. Supported file formats: iCalendar

```csharp
public static Appointment Load(string filePath)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String | A file path |

### Return Value {#return-value}

A read [`Appointment`](../)

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| ArgumentException | *filePath* is `null` or `empty` |

### See Also {#see-also}

* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)

---

## Load(string, AppointmentLoadOptions) {#load_4}

Loads [`Appointment`](../) from the file. Supported file formats: iCalendar A file path.Represents appointment load options[`AppointmentLoadOptions`](../../appointmentloadoptions/).A read [`Appointment`](../).

```csharp
public static Appointment Load(string filePath, AppointmentLoadOptions options)
```

### See Also {#see-also-1}

* class [AppointmentLoadOptions](../../appointmentloadoptions/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)

---

## Load(Stream) {#load}

Loads [`Appointment`](../) from the stream

```csharp
public static Appointment Load(Stream stream)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | Stream | A stream to load from |

### Return Value {#return-value-1}

A read [`Appointment`](../)

### Exceptions {#exceptions-1}

| exception | condition |
| --- | --- |
| ArgumentNullException | *stream* is `null` |
| NotSupportedException | *stream* does not support reading |

### See Also {#see-also-2}

* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)

---

## Load(Stream, bool) {#load_2}

Loads [`Appointment`](../) from the stream

```csharp
public static Appointment Load(Stream stream, bool applyLocalTimeZone)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | Stream | A stream to load from |
| applyLocalTimeZone | Boolean | Convert time to local timezone |

### Return Value {#return-value-2}

A read [`Appointment`](../)

### Exceptions {#exceptions-2}

| exception | condition |
| --- | --- |
| ArgumentNullException | *stream* is `null` |
| NotSupportedException | *stream* does not support reading |

### See Also {#see-also-3}

* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)

---

## Load(Stream, AppointmentLoadOptions) {#load_1}

Loads [`Appointment`](../) from the stream

```csharp
public static Appointment Load(Stream stream, AppointmentLoadOptions options)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | Stream | A stream to load from |
| options | AppointmentLoadOptions | Represents appointment load options |

### Return Value {#return-value-3}

A read [`Appointment`](../)

### Exceptions {#exceptions-3}

| exception | condition |
| --- | --- |
| ArgumentNullException | *stream* is `null` |
| NotSupportedException | *stream* does not support reading |

### See Also {#see-also-4}

* class [AppointmentLoadOptions](../../appointmentloadoptions/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)
