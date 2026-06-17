---
title: "IAsyncEwsClient.GetFolderInfoAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "IAsyncEwsClient method. Gets the folder information"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iasyncewsclient/getfolderinfoasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iasyncewsclient/getfolderinfoasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:57:17+00:00"
---
## IAsyncEwsClient.GetFolderInfoAsync method {#iasyncewsclientgetfolderinfoasync-method}

Gets the folder information

```csharp
public Task<ExchangeFolderInfo> GetFolderInfoAsync(string folder, 
    CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| folder | String | A folder uri, distinguished folder name. path/to/folder can also be used, if UseSlashAsFolderSeparator is set |
| cancellationToken | CancellationToken | The cancellation token |

### Return Value {#return-value}

A [`ExchangeFolderInfo`](../../../aspose.email.clients.exchange/exchangefolderinfo/) that represents the folder information

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *folder* is `null` or `empty` |
| [ExchangeException](../../../aspose.email/exchangeexception/) | Server responded an error message |

### See Also {#see-also}

* class [ExchangeFolderInfo](../../../aspose.email.clients.exchange/exchangefolderinfo/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)
