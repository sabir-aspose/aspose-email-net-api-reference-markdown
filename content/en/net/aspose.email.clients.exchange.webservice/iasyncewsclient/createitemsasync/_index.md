---
title: "IAsyncEwsClient.CreateItemsAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "IAsyncEwsClient method. Creates the specified items in the specified folder"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iasyncewsclient/createitemsasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iasyncewsclient/createitemsasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:56:57+00:00"
---
## IAsyncEwsClient.CreateItemsAsync method {#iasyncewsclientcreateitemsasync-method}

Creates the specified items in the specified folder

```csharp
public Task<IEnumerable<ExchangeUploadItemResult>> CreateItemsAsync(
    IEnumerable<ExchangeStreamedItem> items, string parentFolderUri, 
    CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| items | IEnumerable`1 | The items to be uploaded |
| parentFolderUri | String | Specifies the folder in which to place the items |
| cancellationToken | CancellationToken | The cancellation token. |

### Return Value {#return-value}

An array of [`ExchangeUploadItemResult`](../../exchangeuploaditemresult/)

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *items* is `null` |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *items* is `empty` |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *parentFolderUri* is `null` or `empty` |

### See Also {#see-also}

* class [ExchangeUploadItemResult](../../exchangeuploaditemresult/)
* class [ExchangeStreamedItem](../../exchangestreameditem/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)
