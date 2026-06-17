---
title: "IAsyncImapClient.BackupAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "IAsyncImapClient method. Backups the content of the specified folders"
type: docs
url: "/net/aspose.email.clients.imap/iasyncimapclient/backupasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.imap/iasyncimapclient/backupasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:12:08+00:00"
---
## BackupAsync(ImapFolderInfoCollection, Stream, BackupSettings, IConnection, CancellationToken) {#backupasync}

Backups the content of the specified folders

```csharp
public Task BackupAsync(ImapFolderInfoCollection folders, Stream stream, BackupSettings options, 
    IConnection connection = null, CancellationToken token = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | ImapFolderInfoCollection | Connection to a server |
| folders | Stream | A folders to backup |
| stream | BackupSettings | A stream to write into |
| options | IConnection | A backup options |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value}

Task object, with delegate for this operation

### See Also {#see-also}

* class [ImapFolderInfoCollection](../../imapfolderinfocollection/)
* class [BackupSettings](../../backupsettings/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)

---

## BackupAsync(ImapFolderInfoCollection, string, BackupSettings, IConnection, CancellationToken) {#backupasync_1}

Backups the content of the specified folders

```csharp
public Task BackupAsync(ImapFolderInfoCollection folders, string fileName, BackupSettings options, 
    IConnection connection = null, CancellationToken token = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | ImapFolderInfoCollection | Connection to a server |
| folders | String | A folders to backup |
| fileName | BackupSettings | A path to the presonal storage file |
| options | IConnection | A backup options |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-1}

Task object, with delegate for this operation

### See Also {#see-also-1}

* class [ImapFolderInfoCollection](../../imapfolderinfocollection/)
* class [BackupSettings](../../backupsettings/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)
