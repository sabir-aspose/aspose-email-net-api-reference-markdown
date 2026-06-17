---
title: "MapiMessageItemBase.Subject"
second_title: "Aspose.Email for .NET API Reference"
description: "MapiMessageItemBase property. Gets or sets the subject of the message"
type: docs
url: "/net/aspose.email.mapi/mapimessageitembase/subject/"
source_url: "https://reference.aspose.com/email/net/aspose.email.mapi/mapimessageitembase/subject/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:30:31+00:00"
---
## MapiMessageItemBase.Subject property {#mapimessageitembasesubject-property}

Gets or sets the subject of the message.

```csharp
public string Subject { get; set; }
```

### Property Value {#property-value}

The string that represents message subject.

## Remarks {#remarks}

When setting a value, the values of SubjectPrefix(PR_SUBJECT_PREFIX) and NormalizedSubject(PR_NORMALIZED_SUBJECT) properties are updated as well. If Subject has no prefix, the value of SubjectPrefix property is set null. When setting a null value or empty string, the values of Subject, SubjectPrefix, NormalizedSubject properties are set null.

### See Also {#see-also}

* class [MapiMessageItemBase](../)
* namespace [Aspose.Email.Mapi](../../mapimessageitembase/)
* assembly [Aspose.Email](../../../)
