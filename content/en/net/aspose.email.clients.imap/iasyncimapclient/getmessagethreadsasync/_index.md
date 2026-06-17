---
title: "IAsyncImapClient.GetMessageThreadsAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "IAsyncImapClient method. Get message threads"
type: docs
url: "/net/aspose.email.clients.imap/iasyncimapclient/getmessagethreadsasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.imap/iasyncimapclient/getmessagethreadsasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:12:21+00:00"
---
## IAsyncImapClient.GetMessageThreadsAsync method {#iasyncimapclientgetmessagethreadsasync-method}

Get message threads.

```csharp
public Task<IEnumerable<MessageThreadResult>> GetMessageThreadsAsync(
    BaseSearchConditions conditions, IConnection connection = null, 
    CancellationToken token = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | BaseSearchConditions | Connection to a server |
| conditions | IConnection | Thread conditions. |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value}

Message threads

### See Also {#see-also}

* class [MessageThreadResult](../../messagethreadresult/)
* class [BaseSearchConditions](../../basesearchconditions/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)
