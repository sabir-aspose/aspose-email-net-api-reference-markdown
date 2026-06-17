---
title: "IAsyncImapClient.RestoreAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "IAsyncImapClient method. Begins to restore imap folders from the given personal storage"
type: docs
url: "/net/aspose.email.clients.imap/iasyncimapclient/restoreasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.imap/iasyncimapclient/restoreasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:12:34+00:00"
---
## IAsyncImapClient.RestoreAsync method {#iasyncimapclientrestoreasync-method}

Begins to restore imap folders from the given personal storage.

```csharp
public Task RestoreAsync(PersonalStorage pst, RestoreSettings settings, 
    CancellationToken token = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| pst | PersonalStorage | A personal storage containing the backuped imap folders. |
| settings | RestoreSettings | The restore settings |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value}

Task object, with delegate for this operation

### See Also {#see-also}

* class [PersonalStorage](../../../aspose.email.storage.pst/personalstorage/)
* class [RestoreSettings](../../restoresettings/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)
