---
title: "IAsyncEwsClient.BackupAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "IAsyncEwsClient method. Backups the content of the specified folders"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iasyncewsclient/backupasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iasyncewsclient/backupasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:56:50+00:00"
---
## BackupAsync(ExchangeFolderInfoCollection, string, BackupOptions, CancellationToken) {#backupasync_1}

Backups the content of the specified folders.

```csharp
public Task BackupAsync(ExchangeFolderInfoCollection folders, string fileName, 
    BackupOptions options, CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| folders | ExchangeFolderInfoCollection | The collection of folders to backup. |
| fileName | String | The path to the personal storage file. |
| options | BackupOptions | The backup options. |
| cancellationToken | CancellationToken | The cancellation token. |

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | A *fileName* is `null` or `empty`. |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *folders* is `null`. |

### See Also {#see-also}

* class [ExchangeFolderInfoCollection](../../../aspose.email.clients.exchange/exchangefolderinfocollection/)
* enum [BackupOptions](../../../aspose.email.storage.pst/backupoptions/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)

---

## BackupAsync(ExchangeFolderInfoCollection, Stream, BackupOptions, CancellationToken) {#backupasync}

Backups the content of the specified folders.

```csharp
public Task BackupAsync(ExchangeFolderInfoCollection folders, Stream stream, BackupOptions options, 
    CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| folders | ExchangeFolderInfoCollection | The collection of folders to backup. |
| stream | Stream | The stream to write into. |
| options | BackupOptions | The backup options. |
| cancellationToken | CancellationToken | The cancellation token. |

### Exceptions {#exceptions-1}

| exception | condition |
| --- | --- |
| NotSupportedException | The given stream does not support writing. |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *folders* or *stream* is `null`. |

### See Also {#see-also-1}

* class [ExchangeFolderInfoCollection](../../../aspose.email.clients.exchange/exchangefolderinfocollection/)
* enum [BackupOptions](../../../aspose.email.storage.pst/backupoptions/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)
