---
title: "CalendarRecurrence.GenerateOccurrences"
second_title: "Aspose.Email for .NET API Reference"
description: "CalendarRecurrence method. Generates the occurrences"
type: docs
url: "/net/aspose.email.calendar.recurrences/calendarrecurrence/generateoccurrences/"
source_url: "https://reference.aspose.com/email/net/aspose.email.calendar.recurrences/calendarrecurrence/generateoccurrences/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:47:35+00:00"
---
## GenerateOccurrences() {#generateoccurrences}

Generates the occurrences.

```csharp
public DateCollection GenerateOccurrences()
```

### Return Value {#return-value}

Collection of dates[`DateCollection`](../../datecollection/).

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| Exception | throws if StartDate is not set. |

### See Also {#see-also}

* class [DateCollection](../../datecollection/)
* class [CalendarRecurrence](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../calendarrecurrence/)
* assembly [Aspose.Email](../../../)

---

## GenerateOccurrences(int) {#generateoccurrences_1}

Generates n next occurrences.

```csharp
public DateCollection GenerateOccurrences(int nNextOccurrences)
```

| Parameter | Type | Description |
| --- | --- | --- |
| nNextOccurrences | Int32 | The amount of needed occurrences. |

### Return Value {#return-value-1}

Collection of dates[`DateCollection`](../../datecollection/).

### Exceptions {#exceptions-1}

| exception | condition |
| --- | --- |
| Exception | throws if StartDate is not set. |
| ArgumentOutOfRangeException | throws if amount of needed occurrences is less or equal zero. |

### See Also {#see-also-1}

* class [DateCollection](../../datecollection/)
* class [CalendarRecurrence](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../calendarrecurrence/)
* assembly [Aspose.Email](../../../)

---

## GenerateOccurrences(DateTime, DateTime) {#generateoccurrences_2}

Generates the occurrences.

```csharp
public DateCollection GenerateOccurrences(DateTime rangeStart, DateTime rangeEnd)
```

| Parameter | Type | Description |
| --- | --- | --- |
| rangeStart | DateTime | The range start. |
| rangeEnd | DateTime | The range end. |

### Return Value {#return-value-2}

Collection of dates[`DateCollection`](../../datecollection/).

### Exceptions {#exceptions-2}

| exception | condition |
| --- | --- |
| Exception | throws if StartDate is not set |

### See Also {#see-also-2}

* class [DateCollection](../../datecollection/)
* class [CalendarRecurrence](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../calendarrecurrence/)
* assembly [Aspose.Email](../../../)

---

## GenerateOccurrences(DateTime, DateTime, int) {#generateoccurrences_3}

Generates n next occurrences.

```csharp
public DateCollection GenerateOccurrences(DateTime rangeStart, DateTime rangeEnd, 
    int nNextOccurrences)
```

| Parameter | Type | Description |
| --- | --- | --- |
| rangeStart | DateTime | The range start. |
| rangeEnd | DateTime | The range end. |
| nNextOccurrences | Int32 | The amount of needed occurrences. |

### Return Value {#return-value-3}

Collection of dates[`DateCollection`](../../datecollection/).

### Exceptions {#exceptions-3}

| exception | condition |
| --- | --- |
| Exception | throws if StartDate is not set. |
| ArgumentOutOfRangeException | throws if amount of needed occurrences is less or equal zero. |

### See Also {#see-also-3}

* class [DateCollection](../../datecollection/)
* class [CalendarRecurrence](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../calendarrecurrence/)
* assembly [Aspose.Email](../../../)
