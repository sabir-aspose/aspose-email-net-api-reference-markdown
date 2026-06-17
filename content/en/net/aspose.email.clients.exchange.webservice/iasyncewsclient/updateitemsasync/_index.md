---
title: "IAsyncEwsClient.UpdateItemsAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "IAsyncEwsClient method. Updates the specified items in to a mailbox"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iasyncewsclient/updateitemsasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iasyncewsclient/updateitemsasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:57:49+00:00"
---
## IAsyncEwsClient.UpdateItemsAsync method {#iasyncewsclientupdateitemsasync-method}

Updates the specified items in to a mailbox.

```csharp
public Task<IEnumerable<ExchangeUploadItemResult>> UpdateItemsAsync(
    IEnumerable<ExchangeStreamedItem> items, CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| items | IEnumerable`1 | The items to be updated. |
| cancellationToken | CancellationToken | The cancellation token. |

### Return Value {#return-value}

An array of [`ExchangeUploadItemResult`](../../exchangeuploaditemresult/)

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *items* is `null` |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *items* is `empty` |

### See Also {#see-also}

* class [ExchangeUploadItemResult](../../exchangeuploaditemresult/)
* class [ExchangeStreamedItem](../../exchangestreameditem/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)
