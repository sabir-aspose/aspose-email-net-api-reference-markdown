---
title: "IAsyncImapClient.ExistFolderAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "IAsyncImapClient method. Check whether this folder exists"
type: docs
url: "/net/aspose.email.clients.imap/iasyncimapclient/existfolderasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.imap/iasyncimapclient/existfolderasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:12:18+00:00"
---
## IAsyncImapClient.ExistFolderAsync method {#iasyncimapclientexistfolderasync-method}

Check whether this folder exists

```csharp
public Task<bool> ExistFolderAsync(string folderName, IConnection connection = null, 
    CancellationToken token = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | String | Connection to a server |
| folderName | IConnection | Name of the folder |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value}

Returns true if the folder is existing, otherwise returns false

### See Also {#see-also}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)
