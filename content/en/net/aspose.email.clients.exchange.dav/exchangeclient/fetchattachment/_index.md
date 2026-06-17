---
title: "ExchangeClient.FetchAttachment"
second_title: "Aspose.Email for .NET API Reference"
description: "ExchangeClient method. Fetches the attachment"
type: docs
url: "/net/aspose.email.clients.exchange.dav/exchangeclient/fetchattachment/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.dav/exchangeclient/fetchattachment/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:54:07+00:00"
---
## ExchangeClient.FetchAttachment method {#exchangeclientfetchattachment-method}

Fetches the attachment

```csharp
public Attachment FetchAttachment(string attachmentUri)
```

| Parameter | Type | Description |
| --- | --- | --- |
| attachmentUri | String | The attachment uri. (Attachment uri can be retrieved using ListMessages(folder, ExchangeListMessagesOptions.FetchAttachmentInformation) method) |

### Return Value {#return-value}

[`Attachment`](../../../aspose.email/attachment/) that represents fetched attachment

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *attachmentUri* is null or empty |

### See Also {#see-also}

* class [Attachment](../../../aspose.email/attachment/)
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)
