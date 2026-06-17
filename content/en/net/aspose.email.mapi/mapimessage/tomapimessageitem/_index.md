---
title: "MapiMessage.ToMapiMessageItem"
second_title: "Aspose.Email for .NET API Reference"
description: "MapiMessage method. Convert MapiMessage to IMapiMessageItem object in dependence with MessageClass"
type: docs
url: "/net/aspose.email.mapi/mapimessage/tomapimessageitem/"
source_url: "https://reference.aspose.com/email/net/aspose.email.mapi/mapimessage/tomapimessageitem/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:30:10+00:00"
---
## MapiMessage.ToMapiMessageItem method {#mapimessagetomapimessageitem-method}

Convert MapiMessage to IMapiMessageItem object in dependence with MessageClass.

```csharp
public IMapiMessageItem ToMapiMessageItem()
```

### Return Value {#return-value}

The IMapiMessageItem interface.

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| NotSupportedException | Thrown when MessageClass doesn’t belong to IPM.Note, IPM.StickyNote, IPM.Contact, IPM.Activity, IPM.Appointment, IPM.Schedule.meeting, IPM.Task. |

## Remarks {#remarks}

Note, that the following message classes are supported by now: IPM.Note, IPM.StickyNote, IPM.Contact, IPM.Activity, IPM.Appointment, IPM.Schedule.meeting, IPM.Task. If MapiMessage has another class, different from these ones, then NotSupportedException is thrown. If MessageClass is IPM.Note, then MapiMessage copy is returned.

### See Also {#see-also}

* interface [IMapiMessageItem](../../imapimessageitem/)
* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)
