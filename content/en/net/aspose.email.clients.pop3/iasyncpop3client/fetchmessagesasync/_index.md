---
title: "IAsyncPop3Client.FetchMessagesAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "IAsyncPop3Client method. Fetches the messages asynchronously"
type: docs
url: "/net/aspose.email.clients.pop3/iasyncpop3client/fetchmessagesasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.pop3/iasyncpop3client/fetchmessagesasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:17:51+00:00"
---
## FetchMessagesAsync(IEnumerable<int>, IConnection, CancellationToken) {#fetchmessagesasync}

Fetches the messages asynchronously

```csharp
public Task<IEnumerable<MailMessage>> FetchMessagesAsync(IEnumerable<int> sequenceNumbers, 
    IConnection connection = null, CancellationToken token = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IEnumerable`1 | Connection to a server |
| sequenceNumbers | IConnection | The sequence numbers of the messages |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value}

The messages

### See Also {#see-also}

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncPop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../iasyncpop3client/)
* assembly [Aspose.Email](../../../)

---

## FetchMessagesAsync(IEnumerable<string>, IConnection, CancellationToken) {#fetchmessagesasync_1}

Fetches the messages asynchronously

```csharp
public Task<IEnumerable<MailMessage>> FetchMessagesAsync(IEnumerable<string> uIds, 
    IConnection connection = null, CancellationToken token = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IEnumerable`1 | Connection to a server |
| uIds | IConnection | The sequence numbers of the messages |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-1}

The messages

### See Also {#see-also-1}

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncPop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../iasyncpop3client/)
* assembly [Aspose.Email](../../../)
