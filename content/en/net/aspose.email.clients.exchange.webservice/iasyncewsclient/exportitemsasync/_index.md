---
title: "IAsyncEwsClient.ExportItemsAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "IAsyncEwsClient method. Exports the specified items from mailbox"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iasyncewsclient/exportitemsasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iasyncewsclient/exportitemsasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:57:05+00:00"
---
## IAsyncEwsClient.ExportItemsAsync method {#iasyncewsclientexportitemsasync-method}

Exports the specified items from mailbox

```csharp
public Task<IEnumerable<ExchangeStreamedItem>> ExportItemsAsync(IEnumerable<string> itemIds, 
    CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| itemIds | IEnumerable`1 | Ids of items to be exported |
| cancellationToken | CancellationToken | The cancellation token. |

### Return Value {#return-value}

An array of [`ExchangeStreamedItem`](../../exchangestreameditem/)

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *itemIds* is `null` |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *itemIds* is `empty` |

### See Also {#see-also}

* class [ExchangeStreamedItem](../../exchangestreameditem/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)
