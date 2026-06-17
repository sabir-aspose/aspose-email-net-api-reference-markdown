---
title: "IAsyncEwsClient.DeleteFoldersAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "IAsyncEwsClient method. Deletes the folders"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iasyncewsclient/deletefoldersasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iasyncewsclient/deletefoldersasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:57:01+00:00"
---
## IAsyncEwsClient.DeleteFoldersAsync method {#iasyncewsclientdeletefoldersasync-method}

Deletes the folders

```csharp
public Task DeleteFoldersAsync(IEnumerable<string> folderUris, bool deletePermanently = false, 
    CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| folderUris | IEnumerable`1 | The list of folder URIs |
| deletePermanently | Boolean | Indicates whether the folder should be deleted permanently or should be moved into DeletedItems folder |
| cancellationToken | CancellationToken | The cancellation token. |

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *folderUris* is `null` |

### See Also {#see-also}

* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)
