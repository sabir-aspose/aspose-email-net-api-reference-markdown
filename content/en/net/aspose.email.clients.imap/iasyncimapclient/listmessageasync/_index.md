---
title: "IAsyncImapClient.ListMessageAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "IAsyncImapClient method. Gets information about a message"
type: docs
url: "/net/aspose.email.clients.imap/iasyncimapclient/listmessageasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.imap/iasyncimapclient/listmessageasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:12:27+00:00"
---
## ListMessageAsync(int, IEnumerable<string>, IConnection, CancellationToken) {#listmessageasync}

Gets information about a message.

```csharp
public Task<ImapMessageInfo> ListMessageAsync(int sequenceNumber, 
    IEnumerable<string> messageExtraFields = null, IConnection connection = null, 
    CancellationToken token = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | Int32 | Connection to a server |
| sequenceNumber | IEnumerable`1 | The sequence number of message |
| messageExtraFields | IConnection | List of extra parameters for a message wich will be requested. |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value}

Task object, with delegate for this operation

### See Also {#see-also}

* class [ImapMessageInfo](../../imapmessageinfo/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessageAsync(string, IEnumerable<string>, IConnection, CancellationToken) {#listmessageasync_1}

Gets information about a message.

```csharp
public Task<ImapMessageInfo> ListMessageAsync(string uniqueId, 
    IEnumerable<string> messageExtraFields = null, IConnection connection = null, 
    CancellationToken token = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | String | Connection to a server |
| uniqueId | IEnumerable`1 | The unique Id of the message |
| messageExtraFields | IConnection | List of extra parameters for a message wich will be requested. |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-1}

Task object, with delegate for this operation

### See Also {#see-also-1}

* class [ImapMessageInfo](../../imapmessageinfo/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)
