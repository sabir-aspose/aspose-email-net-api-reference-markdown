---
title: "Pop3Client.FetchMessages"
second_title: "Aspose.Email for .NET API Reference"
description: "Pop3Client method. Fetches the messages"
type: docs
url: "/net/aspose.email.clients.pop3/pop3client/fetchmessages/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.pop3/pop3client/fetchmessages/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:18:11+00:00"
---
## FetchMessages(IEnumerable<int>) {#fetchmessages_2}

Fetches the messages

```csharp
public IList<MailMessage> FetchMessages(IEnumerable<int> sequenceNumbers)
```

| Parameter | Type | Description |
| --- | --- | --- |
| sequenceNumbers | IEnumerable`1 | The sequence numbers of the messages |

### Return Value {#return-value}

List of [`MailMessage`](../../../aspose.email/mailmessage/) objects

### See Also {#see-also}

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## FetchMessages(IEnumerable<string>) {#fetchmessages_3}

Fetches the messages

```csharp
public IList<MailMessage> FetchMessages(IEnumerable<string> uids)
```

| Parameter | Type | Description |
| --- | --- | --- |
| uids | IEnumerable`1 | The sequence numbers of the messages |

### Return Value {#return-value-1}

List of [`MailMessage`](../../../aspose.email/mailmessage/) objects

### See Also {#see-also-1}

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## FetchMessages(IConnection, IEnumerable<int>) {#fetchmessages}

Fetches the messages

```csharp
public IList<MailMessage> FetchMessages(IConnection connection, IEnumerable<int> sequenceNumbers)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| sequenceNumbers | IEnumerable`1 | The sequence numbers of the messages |

### Return Value {#return-value-2}

List of [`MailMessage`](../../../aspose.email/mailmessage/) objects

### See Also {#see-also-2}

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## FetchMessages(IConnection, IEnumerable<string>) {#fetchmessages_1}

Fetches the messages

```csharp
public IList<MailMessage> FetchMessages(IConnection connection, IEnumerable<string> uids)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| uids | IEnumerable`1 | The sequence numbers of the messages |

### Return Value {#return-value-3}

List of [`MailMessage`](../../../aspose.email/mailmessage/) objects

### See Also {#see-also-3}

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)
