---
title: "IAsyncImapClient.SelectFolderAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "IAsyncImapClient method. Selects the specified folder"
type: docs
url: "/net/aspose.email.clients.imap/iasyncimapclient/selectfolderasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.imap/iasyncimapclient/selectfolderasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:12:35+00:00"
---
## IAsyncImapClient.SelectFolderAsync method {#iasyncimapclientselectfolderasync-method}

Selects the specified folder

```csharp
public Task SelectFolderAsync(string folderName, bool? readOnly = false, 
    IConnection connection = null, CancellationToken token = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | String | Connection to a server |
| folderName | Nullable`1 | Folder to be selected |
| readOnly | IConnection | Specifies whether the folder is to be selected as read-only |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value}

Task object, with delegate for this operation

### See Also {#see-also}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)
