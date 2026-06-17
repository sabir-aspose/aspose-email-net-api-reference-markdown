---
title: "IAsyncImapClient.GetFolderInfoAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "IAsyncImapClient method. Returns information about the specified folder without selecting it"
type: docs
url: "/net/aspose.email.clients.imap/iasyncimapclient/getfolderinfoasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.imap/iasyncimapclient/getfolderinfoasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:12:20+00:00"
---
## IAsyncImapClient.GetFolderInfoAsync method {#iasyncimapclientgetfolderinfoasync-method}

Returns information about the specified folder without selecting it

```csharp
public Task<ImapFolderInfo> GetFolderInfoAsync(string folderName, IConnection connection = null, 
    CancellationToken token = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | String | Connection to a server |
| folderName | IConnection | Folder to retrieve information about |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value}

The specified folder information

### See Also {#see-also}

* class [ImapFolderInfo](../../imapfolderinfo/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)
