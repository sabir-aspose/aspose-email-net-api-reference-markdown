---
title: "MapiMessage.SentRepresentingEmailAddress"
second_title: "Aspose.Email for .NET API Reference"
description: "MapiMessage property. Gets or sets the email address for the messaging user represented by the sender"
type: docs
url: "/net/aspose.email.mapi/mapimessage/sentrepresentingemailaddress/"
source_url: "https://reference.aspose.com/email/net/aspose.email.mapi/mapimessage/sentrepresentingemailaddress/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:30:06+00:00"
---
## MapiMessage.SentRepresentingEmailAddress property {#mapimessagesentrepresentingemailaddress-property}

Gets or sets the e-mail address for the messaging user represented by the sender.

```csharp
public string SentRepresentingEmailAddress { get; set; }
```

### Property Value {#property-value}

The string that represents sent representing email address.

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| ArgumentException | throws if email address is not in a recognized format. |

## Remarks {#remarks}

When setting a value, the values of PR_SENT_REPRESENTING_SEARCH_KEY and PR_SENT_REPRESENTING_ENTRYID properties are updated as well. When setting a null value or empty string, the values of the property are set null.

### See Also {#see-also}

* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)
