---
title: "IAsyncEwsClient.FolderExistsAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "IAsyncEwsClient method. Checks whether the specified folder exists"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iasyncewsclient/folderexistsasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iasyncewsclient/folderexistsasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:57:14+00:00"
---
## IAsyncEwsClient.FolderExistsAsync method {#iasyncewsclientfolderexistsasync-method}

Checks whether the specified folder exists.

```csharp
public Task<bool> FolderExistsAsync(string parentFolderUri, string folderName, 
    CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| parentFolderUri | String | An uri of parent folder. |
| folderName | String | A folder name. |
| cancellationToken | CancellationToken | The cancellation token. |

### Return Value {#return-value}

`true` if the specified folder exists in the specified parent folder; otherwise, `false`.

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *parentFolderUri* or *folderName* is `null` or `empty` |

### See Also {#see-also}

* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)
