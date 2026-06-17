---
title: "ByDay.NthOccurrence"
second_title: "Aspose.Email for .NET API Reference"
description: "ByDay property. Gets or sets the nth occurrence of the day of the week"
type: docs
url: "/net/aspose.email.calendar.recurrences/byday/nthoccurrence/"
source_url: "https://reference.aspose.com/email/net/aspose.email.calendar.recurrences/byday/nthoccurrence/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:47:22+00:00"
---
## ByDay.NthOccurrence property {#bydaynthoccurrence-property}

Gets or sets the nth occurrence of the day of the week.

```csharp
public int NthOccurrence { get; set; }
```

## Remarks {#remarks}

Valid range for this property is from -53 to 53.

Positive values represent Nth occurrence from the beginning of the period, for example NthOccurrence = 1, represents 1st occurrence of the day of the week.

Negative values represent Nth occurrence from the end of the period, for example NthOccurrence = -1, represents last occurrence of the day of the week.

When NthOccurrence is zero, it represents all occurrences of the specified day of the week. For example, BYDAY=MO has NthOccurrence zero and represents all Mondays in the set.

### See Also {#see-also}

* class [ByDay](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../byday/)
* assembly [Aspose.Email](../../../)
