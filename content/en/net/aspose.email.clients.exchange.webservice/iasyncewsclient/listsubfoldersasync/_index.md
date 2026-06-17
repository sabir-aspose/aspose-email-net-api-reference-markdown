---
title: "IAsyncEwsClient.ListSubFoldersAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "IAsyncEwsClient method. Gets collection of child folders from parent"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iasyncewsclient/listsubfoldersasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iasyncewsclient/listsubfoldersasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:57:29+00:00"
---
## IAsyncEwsClient.ListSubFoldersAsync method {#iasyncewsclientlistsubfoldersasync-method}

Gets collection of child folders from parent

```csharp
public Task<ExchangeFolderInfoCollection> ListSubFoldersAsync(string mailbox, 
    string parentFolderUri, CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| mailbox | String | The mailbox that is used to initialize the folder id class. |
| parentFolderUri | String | A parent folder |
| cancellationToken | CancellationToken | The cancellation token. |

### Return Value {#return-value}

[`ExchangeFolderInfoCollection`](../../../aspose.email.clients.exchange/exchangefolderinfocollection/) that contains subfolders from the parent folder

### See Also {#see-also}

* class [ExchangeFolderInfoCollection](../../../aspose.email.clients.exchange/exchangefolderinfocollection/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)
