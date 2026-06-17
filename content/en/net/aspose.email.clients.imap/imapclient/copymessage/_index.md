---
title: "ImapClient.CopyMessage"
second_title: "Aspose.Email for .NET API Reference"
description: "ImapClient method. Copies the message"
type: docs
url: "/net/aspose.email.clients.imap/imapclient/copymessage/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.imap/imapclient/copymessage/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:13:08+00:00"
---
## CopyMessage(IConnection, int, string) {#copymessage}

Copies the message

```csharp
public string CopyMessage(IConnection connection, int sequenceNumber, string folderName)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| sequenceNumber | Int32 | The sequence number of the message |
| folderName | String | Folder name where a message is to be copied |

### Return Value {#return-value}

If server supports UIDPLUS extension returns unique id of the copied message, otherwise returns null Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315)

### See Also {#see-also}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## CopyMessage(IConnection, string, string) {#copymessage_1}

Copies the message

```csharp
public string CopyMessage(IConnection connection, string uniqueId, string folderName)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| uniqueId | String | The uid of the message |
| folderName | String | Folder name where a message is to be copied |

### Return Value {#return-value-1}

If server supports UIDPLUS extension returns unique id of the copied message, otherwise returns null Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315)

### See Also {#see-also-1}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## CopyMessage(int, string) {#copymessage_2}

Copies the message

```csharp
public string CopyMessage(int sequenceNumber, string folderName)
```

| Parameter | Type | Description |
| --- | --- | --- |
| sequenceNumber | Int32 | The sequence number of the message |
| folderName | String | Folder name where a message is to be copied |

### Return Value {#return-value-2}

If server supports UIDPLUS extension returns unique id of the copied message, otherwise returns null Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315)

### See Also {#see-also-2}

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## CopyMessage(string, string) {#copymessage_3}

Copies the message

```csharp
public string CopyMessage(string uniqueId, string folderName)
```

| Parameter | Type | Description |
| --- | --- | --- |
| uniqueId | String | The uid of the message |
| folderName | String | Folder name where a message is to be copied |

### Return Value {#return-value-3}

If server supports UIDPLUS extension returns unique id of the copied message, otherwise returns null Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315)

### See Also {#see-also-3}

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)
