---
title: "IAsyncEwsClient.RestoreAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "IAsyncEwsClient method. Restores the specified exchange folders from the given personal storage"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iasyncewsclient/restoreasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iasyncewsclient/restoreasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:57:40+00:00"
---
## IAsyncEwsClient.RestoreAsync method {#iasyncewsclientrestoreasync-method}

Restores the specified exchange folders from the given personal storage.

```csharp
public Task RestoreAsync(PersonalStorage pst, RestoreSettings settings, 
    CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| pst | PersonalStorage | A personal storage containing the backuped exchange folders. |
| settings | RestoreSettings | The restore settings. |
| cancellationToken | CancellationToken | The cancellation token. |

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *pst* is `null`. |

### See Also {#see-also}

* class [PersonalStorage](../../../aspose.email.storage.pst/personalstorage/)
* class [RestoreSettings](../../restoresettings/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)
