---
title: "MapiMessage.SenderEmailAddress"
second_title: "Aspose.Email for .NET API Reference"
description: "MapiMessage property. Gets or sets the message senders email address"
type: docs
url: "/net/aspose.email.mapi/mapimessage/senderemailaddress/"
source_url: "https://reference.aspose.com/email/net/aspose.email.mapi/mapimessage/senderemailaddress/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:30:02+00:00"
---
## MapiMessage.SenderEmailAddress property {#mapimessagesenderemailaddress-property}

Gets or sets the message sender’s e-mail address.

```csharp
public string SenderEmailAddress { get; set; }
```

### Property Value {#property-value}

The string that represents sender email address.

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| ArgumentException | throws if sender address is not in a recognized format. |

## Remarks {#remarks}

When setting a value, the values of PR_SENDER_SEARCH_KEY and PR_SENDER_ENTRYID properties are updated as well. When setting a null value or empty string, the values of properties are set null.

### See Also {#see-also}

* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)
