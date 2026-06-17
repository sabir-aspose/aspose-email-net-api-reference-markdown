---
title: "Pop3Client.DeleteMessage"
second_title: "Aspose.Email for .NET API Reference"
description: "Pop3Client method. Deletes the message"
type: docs
url: "/net/aspose.email.clients.pop3/pop3client/deletemessage/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.pop3/pop3client/deletemessage/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:18:06+00:00"
---
## DeleteMessage(IConnection, int) {#deletemessage}

Deletes the message

```csharp
public void DeleteMessage(IConnection connection, int sequenceNumber)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| sequenceNumber | Int32 | The sequence number of the message |

## Remarks {#remarks}

The POP3 server marks the message as deleted. The POP3 server does not actually delete the message until the POP3 session enters the UPDATE state.

### See Also {#see-also}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessage(IConnection, string) {#deletemessage_1}

Deletes the message

```csharp
public void DeleteMessage(IConnection connection, string uniqueId)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| uniqueId | String | The unique id of the message |

## Remarks {#remarks-1}

The POP3 server marks the message as deleted. The POP3 server does not actually delete the message until the POP3 session enters the UPDATE state.

### See Also {#see-also-1}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessage(int) {#deletemessage_2}

Deletes the message

```csharp
public void DeleteMessage(int sequenceNumber)
```

| Parameter | Type | Description |
| --- | --- | --- |
| sequenceNumber | Int32 | The sequence number of the message |

## Remarks {#remarks-2}

The POP3 server marks the message as deleted. The POP3 server does not actually delete the message until the POP3 session enters the UPDATE state.

### See Also {#see-also-2}

* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessage(string) {#deletemessage_3}

Deletes the message

```csharp
public void DeleteMessage(string uniqueId)
```

| Parameter | Type | Description |
| --- | --- | --- |
| uniqueId | String | The unique id of the message |

## Remarks {#remarks-3}

The POP3 server marks the message as deleted. The POP3 server does not actually delete the message until the POP3 session enters the UPDATE state.

### See Also {#see-also-3}

* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)
