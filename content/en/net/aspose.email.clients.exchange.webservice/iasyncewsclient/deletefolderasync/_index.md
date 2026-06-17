---
title: "IAsyncEwsClient.DeleteFolderAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "IAsyncEwsClient method. Deletes the folder"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iasyncewsclient/deletefolderasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iasyncewsclient/deletefolderasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:57:01+00:00"
---
## IAsyncEwsClient.DeleteFolderAsync method {#iasyncewsclientdeletefolderasync-method}

Deletes the folder

```csharp
public Task DeleteFolderAsync(string folderUri, bool deletePermanently = false, 
    CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| folderUri | String | The folder URI |
| deletePermanently | Boolean | Indicates whether the folder should be deleted permanently or should be moved into DeletedItems folder |
| cancellationToken | CancellationToken | The cancellation token. |

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *folderUri* is `null` or empty |

### See Also {#see-also}

* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)
