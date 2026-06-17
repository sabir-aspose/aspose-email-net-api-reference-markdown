---
title: "IAsyncEwsClient.EmptyFolderAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "IAsyncEwsClient method. Empties the specified folder"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iasyncewsclient/emptyfolderasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iasyncewsclient/emptyfolderasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:57:04+00:00"
---
## IAsyncEwsClient.EmptyFolderAsync method {#iasyncewsclientemptyfolderasync-method}

Empties the specified folder

```csharp
public Task EmptyFolderAsync(string folderUri, 
    EmptyFolderOptions options = EmptyFolderOptions.None, 
    CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| folderUri | String | Specifies the folder to be empty |
| options | EmptyFolderOptions | Specifies the options of clearing folder |
| cancellationToken | CancellationToken | The cancellation token. |

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| [ExchangeException](../../../aspose.email/exchangeexception/) | EmptyFolder operation failed |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *folderUri* is `null` or `empty` |

### See Also {#see-also}

* enum [EmptyFolderOptions](../../emptyfolderoptions/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)
