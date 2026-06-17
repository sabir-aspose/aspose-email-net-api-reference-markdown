---
title: "MailConversionOptions.PreserveEmbeddedMessageFormat"
second_title: "Aspose.Email for .NET API Reference"
description: "MailConversionOptions property. Gets or sets a value indicating whether it is necessary to preserve MSG format of embedded message at converting to MailMessage. By default the value is false"
type: docs
url: "/net/aspose.email.mapi/mailconversionoptions/preserveembeddedmessageformat/"
source_url: "https://reference.aspose.com/email/net/aspose.email.mapi/mailconversionoptions/preserveembeddedmessageformat/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:24:02+00:00"
---
## MailConversionOptions.PreserveEmbeddedMessageFormat property {#mailconversionoptionspreserveembeddedmessageformat-property}

Gets or sets a value indicating whether it is necessary to preserve MSG format of embedded message at converting to MailMessage. By default the value is false.

```csharp
public bool PreserveEmbeddedMessageFormat { get; set; }
```

## Remarks {#remarks}

Generally, embedded messages have the same format (EML or MSG) as the underlying message. By default, when converting from MSG to EML and vice versa, embedded messages are also converted to the target format. Setting the property to true preserves the original format of the embedded messages.

### See Also {#see-also}

* class [MailConversionOptions](../)
* namespace [Aspose.Email.Mapi](../../mailconversionoptions/)
* assembly [Aspose.Email](../../../)
