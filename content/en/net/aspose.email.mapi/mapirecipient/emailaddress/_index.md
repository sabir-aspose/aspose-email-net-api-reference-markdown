---
title: "MapiRecipient.EmailAddress"
second_title: "Aspose.Email for .NET API Reference"
description: "MapiRecipient property. Gets or sets the email address of the message recipient or sender"
type: docs
url: "/net/aspose.email.mapi/mapirecipient/emailaddress/"
source_url: "https://reference.aspose.com/email/net/aspose.email.mapi/mapirecipient/emailaddress/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:32:39+00:00"
---
## MapiRecipient.EmailAddress property {#mapirecipientemailaddress-property}

Gets or sets the email address of the message recipient or sender.

```csharp
public string EmailAddress { get; set; }
```

### Property Value {#property-value}

The email address.

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| ArgumentNullException | throws if recipient address is null or empty. |
| ArgumentException | throws if recipient address is not in a recognized format. |

## Remarks {#remarks}

Note, this property displays an address in SMTP format. It means that if MapiRecipient.AddressType == “EX” and MapiPropertyTag.PR_EMAIL_ADDRESS contain an address in Exchange-style, the value for mapiRecipient.EmailAddress property filling is picked from PR_SMTP_ADDRESS. When setting a value, the values of PR_SEARCH_KEY and PR_ENTRYID properties are updated as well.

### See Also {#see-also}

* class [MapiRecipient](../)
* namespace [Aspose.Email.Mapi](../../mapirecipient/)
* assembly [Aspose.Email](../../../)
