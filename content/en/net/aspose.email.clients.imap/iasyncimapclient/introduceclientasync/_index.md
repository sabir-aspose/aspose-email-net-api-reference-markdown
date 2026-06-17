---
title: "IAsyncImapClient.IntroduceClientAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "IAsyncImapClient method. Introduces client information to a server"
type: docs
url: "/net/aspose.email.clients.imap/iasyncimapclient/introduceclientasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.imap/iasyncimapclient/introduceclientasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:12:25+00:00"
---
## IAsyncImapClient.IntroduceClientAsync method {#iasyncimapclientintroduceclientasync-method}

Introduces client information to a server.

```csharp
public Task<ImapIdentificationInfo> IntroduceClientAsync(
    ImapIdentificationInfo clientIdentificationInfo, IConnection connection = null, 
    CancellationToken token = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | ImapIdentificationInfo | Connection to a server |
| clientIdentificationInfo | IConnection | Client identification information |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value}

Returns server identification information

### See Also {#see-also}

* class [ImapIdentificationInfo](../../imapidentificationinfo/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)
