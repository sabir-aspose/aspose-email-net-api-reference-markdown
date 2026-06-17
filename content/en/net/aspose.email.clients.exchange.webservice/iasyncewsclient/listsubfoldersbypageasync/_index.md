---
title: "IAsyncEwsClient.ListSubFoldersByPageAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "IAsyncEwsClient method. Searches the specified folder in the given parent folder with paging Method supports paging"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iasyncewsclient/listsubfoldersbypageasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iasyncewsclient/listsubfoldersbypageasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:57:30+00:00"
---
## IAsyncEwsClient.ListSubFoldersByPageAsync method {#iasyncewsclientlistsubfoldersbypageasync-method}

Searches the specified folder in the given parent folder with paging Method supports paging.

```csharp
public Task<ExchangeFolderPageInfo> ListSubFoldersByPageAsync(string parentFolderUri, 
    PageInfo page, CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| parentFolderUri | String | A parent folder URI |
| page | PageInfo | A page info |
| cancellationToken | CancellationToken | The cancellation token. |

### Return Value {#return-value}

A [`ExchangeFolderPageInfo`](../../../aspose.email.clients.exchange/exchangefolderpageinfo/) containing the found folder if folder name is specified; otherwise, returns all subfolders

### See Also {#see-also}

* class [ExchangeFolderPageInfo](../../../aspose.email.clients.exchange/exchangefolderpageinfo/)
* class [PageInfo](../../../aspose.email.clients/pageinfo/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)
