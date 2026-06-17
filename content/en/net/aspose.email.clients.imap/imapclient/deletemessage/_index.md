---
title: "ImapClient.DeleteMessage"
second_title: "Aspose.Email for .NET API Reference"
description: "ImapClient method. Marks a message with the specified sequence number as deleted"
type: docs
url: "/net/aspose.email.clients.imap/imapclient/deletemessage/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.imap/imapclient/deletemessage/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:13:18+00:00"
---
## DeleteMessage(IConnection, int) {#deletemessage}

Marks a message with the specified sequence number as deleted

```csharp
public void DeleteMessage(IConnection connection, int sequenceNumber)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| sequenceNumber | Int32 | Sequence number of a message |

### See Also {#see-also}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessage(IConnection, string) {#deletemessage_2}

Marks a message with the specified sequence number as deleted

```csharp
public void DeleteMessage(IConnection connection, string uniqueId)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| uniqueId | String | The uid of the message |

### See Also {#see-also-1}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessage(int) {#deletemessage_6}

Marks a message with the specified sequence number as deleted

```csharp
public void DeleteMessage(int sequenceNumber)
```

| Parameter | Type | Description |
| --- | --- | --- |
| sequenceNumber | Int32 | Sequence number of a message |

### See Also {#see-also-2}

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessage(string) {#deletemessage_8}

Marks a message with the specified sequence number as deleted

```csharp
public void DeleteMessage(string uniqueId)
```

| Parameter | Type | Description |
| --- | --- | --- |
| uniqueId | String | The uid of the message |

### See Also {#see-also-3}

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessage(IConnection, int, long) {#deletemessage_1}

Marks a message with the specified sequence number as deleted

```csharp
public void DeleteMessage(IConnection connection, int sequenceNumber, long modificationSequence)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| sequenceNumber | Int32 | Sequence number of a message |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |

### See Also {#see-also-4}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessage(IConnection, string, long) {#deletemessage_4}

Marks a message with the specified unique identifier as deleted

```csharp
public void DeleteMessage(IConnection connection, string uniqueId, long modificationSequence)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| uniqueId | String | The uid of the message |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |

### See Also {#see-also-5}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessage(int, long) {#deletemessage_7}

Marks a message with the specified sequence number as deleted

```csharp
public void DeleteMessage(int sequenceNumber, long modificationSequence)
```

| Parameter | Type | Description |
| --- | --- | --- |
| sequenceNumber | Int32 | Sequence number of a message |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |

### See Also {#see-also-6}

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessage(string, long) {#deletemessage_10}

Marks a message with the specified unique identifier as deleted

```csharp
public void DeleteMessage(string uniqueId, long modificationSequence)
```

| Parameter | Type | Description |
| --- | --- | --- |
| uniqueId | String | The uid of the message |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |

### See Also {#see-also-7}

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessage(string, bool) {#deletemessage_9}

Marks a message with the specified unique identifier as deleted and commits the deletions if user specifies this. This method works only if server supports UIDPLUS extension. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315)

```csharp
public void DeleteMessage(string uniqueId, bool commitNow)
```

| Parameter | Type | Description |
| --- | --- | --- |
| uniqueId | String | The uid of the message |
| commitNow | Boolean | Defines whether message must be commited now. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315) |

### See Also {#see-also-8}

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessage(IConnection, string, bool) {#deletemessage_3}

Marks a message with the specified unique identifier as deleted and commits the deletions if user specifies this. This method works only if server supports UIDPLUS extension. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315)

```csharp
public void DeleteMessage(IConnection connection, string uniqueId, bool commitNow)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| uniqueId | String | The uid of the message |
| commitNow | Boolean | Defines whether message must be commited now. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315) |

### See Also {#see-also-9}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessage(string, long, bool) {#deletemessage_11}

Marks a message with the specified unique identifier as deleted and commits the deletions if user specifies this. This method works only if server supports UIDPLUS extension. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315)

```csharp
public void DeleteMessage(string uniqueId, long modificationSequence, bool commitNow)
```

| Parameter | Type | Description |
| --- | --- | --- |
| uniqueId | String | The uid of the message |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |
| commitNow | Boolean | Defines whether message must be commited now. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315) |

### See Also {#see-also-10}

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessage(IConnection, string, long, bool) {#deletemessage_5}

Marks a message with the specified unique identifier as deleted and commits the deletions if user specifies this. This method works only if server supports UIDPLUS extension. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315)

```csharp
public void DeleteMessage(IConnection connection, string uniqueId, long modificationSequence, 
    bool commitNow)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| uniqueId | String | The uid of the message |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |
| commitNow | Boolean | Defines whether message must be commited now. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315) |

### See Also {#see-also-11}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)
