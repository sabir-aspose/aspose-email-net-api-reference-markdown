---
title: "IAsyncEwsClient.FetchAttachmentAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "IAsyncEwsClient method. Fetches the attachment"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iasyncewsclient/fetchattachmentasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iasyncewsclient/fetchattachmentasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:57:06+00:00"
---
## IAsyncEwsClient.FetchAttachmentAsync method {#iasyncewsclientfetchattachmentasync-method}

Fetches the attachment

```csharp
public Task<Attachment> FetchAttachmentAsync(string attachmentUri, 
    CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| attachmentUri | String | The attachment uri. (Attachment uri can be retrieved using ListMessages(folder, ExchangeListMessagesOptions.FetchAttachmentInformation) method) |
| cancellationToken | CancellationToken | The cancellation token. |

### Return Value {#return-value}

[`Attachment`](../../../aspose.email/attachment/) that represents fetched attachment

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *attachmentUri* is null or empty |

### See Also {#see-also}

* class [Attachment](../../../aspose.email/attachment/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)
