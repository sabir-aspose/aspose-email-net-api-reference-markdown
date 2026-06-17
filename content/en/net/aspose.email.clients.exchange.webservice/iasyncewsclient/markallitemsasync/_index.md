---
title: "IAsyncEwsClient.MarkAllItemsAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "IAsyncEwsClient method. Marks all items in specified folders"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iasyncewsclient/markallitemsasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iasyncewsclient/markallitemsasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:57:35+00:00"
---
## IAsyncEwsClient.MarkAllItemsAsync method {#iasyncewsclientmarkallitemsasync-method}

Marks all items in specified folders.

```csharp
public Task MarkAllItemsAsync(IEnumerable<string> folderIds = null, bool read = true, 
    bool suppressReadReceipts = true, CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| read | IEnumerable`1 | Sets the read/unread state to messages in specified folder. True to mark messages in the folder as read. False to mark messages as unread. |
| suppressReadReceipts | Boolean | True to suppress sending read receipts for messages; otherwise, false. |
| folderIds | Boolean | List of folder URIs for processing. Set to Inbox URI by default. |
| cancellationToken | CancellationToken | The cancellation token. |

### See Also {#see-also}

* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)
