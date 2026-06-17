---
title: "ImapClient.ChangeMessageFlagsAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "ImapClient method. Changes the flags of the message"
type: docs
url: "/net/aspose.email.clients.imap/imapclient/changemessageflagsasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.imap/imapclient/changemessageflagsasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:13:00+00:00"
---
## ChangeMessageFlagsAsync(IEnumerable<int>, ImapMessageFlags, long) {#changemessageflagsasync_41}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(IEnumerable<int> sequenceSet, ImapMessageFlags flags, 
    long modificationSequence)
```

| Parameter | Type | Description |
| --- | --- | --- |
| sequenceSet | IEnumerable`1 | The set of sequence numbers for messages |
| flags | ImapMessageFlags | The flags to be removed |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |

### Return Value {#return-value}

Task object, with delegate for this operation

### See Also {#see-also}

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(IConnection, IEnumerable<string>, ImapMessageFlags, long) {#changemessageflagsasync_17}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(IConnection connection, IEnumerable<string> uidSet, 
    ImapMessageFlags flags, long modificationSequence)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| uidSet | IEnumerable`1 | The set of UID for messages |
| flags | ImapMessageFlags | The flags to be changed |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |

### Return Value {#return-value-1}

Task object, with delegate for this operation

### See Also {#see-also-1}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(IConnection, IEnumerable<int>, ImapMessageFlags, long) {#changemessageflagsasync_13}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(IConnection connection, IEnumerable<int> sequenceSet, 
    ImapMessageFlags flags, long modificationSequence)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| sequenceSet | IEnumerable`1 | The set of sequence numbers for messages |
| flags | ImapMessageFlags | The flags to be removed |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |

### Return Value {#return-value-2}

Task object, with delegate for this operation

### See Also {#see-also-2}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(IEnumerable<ImapMessageInfo>, ImapMessageFlags) {#changemessageflagsasync_36}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(IEnumerable<ImapMessageInfo> messageInfoSet, 
    ImapMessageFlags flags)
```

| Parameter | Type | Description |
| --- | --- | --- |
| messageInfoSet | IEnumerable`1 | The set of ImapMessageInfo |
| flags | ImapMessageFlags | The flags to be changed |

### Return Value {#return-value-3}

Task object, with delegate for this operation

### See Also {#see-also-3}

* class [ImapMessageInfo](../../imapmessageinfo/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(IConnection, IEnumerable<ImapMessageInfo>, ImapMessageFlags) {#changemessageflagsasync_8}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(IConnection connection, 
    IEnumerable<ImapMessageInfo> messageInfoSet, ImapMessageFlags flags)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| messageInfoSet | IEnumerable`1 | The set of ImapMessageInfo |
| flags | ImapMessageFlags | The flags to be changed |

### Return Value {#return-value-4}

Task object, with delegate for this operation

### See Also {#see-also-4}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageInfo](../../imapmessageinfo/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(IEnumerable<ImapMessageInfo>, ImapMessageFlags, long) {#changemessageflagsasync_37}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(IEnumerable<ImapMessageInfo> messageInfoSet, 
    ImapMessageFlags flags, long modificationSequence)
```

| Parameter | Type | Description |
| --- | --- | --- |
| messageInfoSet | IEnumerable`1 | The set of ImapMessageInfo |
| flags | ImapMessageFlags | The flags to be changed |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |

### Return Value {#return-value-5}

Task object, with delegate for this operation

### See Also {#see-also-5}

* class [ImapMessageInfo](../../imapmessageinfo/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(IConnection, IEnumerable<ImapMessageInfo>, ImapMessageFlags, long) {#changemessageflagsasync_9}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(IConnection connection, 
    IEnumerable<ImapMessageInfo> messageInfoSet, ImapMessageFlags flags, long modificationSequence)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| messageInfoSet | IEnumerable`1 | The set of ImapMessageInfo |
| flags | ImapMessageFlags | The flags to be changed |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |

### Return Value {#return-value-6}

Task object, with delegate for this operation

### See Also {#see-also-6}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageInfo](../../imapmessageinfo/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(string, ImapMessageFlags, CancellationToken) {#changemessageflagsasync_51}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(string uniqueId, ImapMessageFlags flags, 
    CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| uniqueId | String | The uid of the message |
| flags | ImapMessageFlags | The flags to be changed |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-7}

Task object, with delegate for this operation

### See Also {#see-also-7}

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(int, ImapMessageFlags, CancellationToken) {#changemessageflagsasync_31}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(int sequenceNumber, ImapMessageFlags flags, 
    CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| sequenceNumber | Int32 | The sequence number of the message |
| flags | ImapMessageFlags | The flags to be removed |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-8}

Task object, with delegate for this operation

### See Also {#see-also-8}

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(IConnection, string, ImapMessageFlags, CancellationToken) {#changemessageflagsasync_23}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(IConnection connection, string uniqueId, 
    ImapMessageFlags flags, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| uniqueId | String | The uid of the message |
| flags | ImapMessageFlags | The flags to be changed |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-9}

Task object, with delegate for this operation

### See Also {#see-also-9}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(IConnection, int, ImapMessageFlags, CancellationToken) {#changemessageflagsasync_3}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(IConnection connection, int sequenceNumber, 
    ImapMessageFlags flags, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| sequenceNumber | Int32 | The sequence number of the message |
| flags | ImapMessageFlags | The flags to be removed |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-10}

Task object, with delegate for this operation

### See Also {#see-also-10}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(string, ImapMessageFlags, long, CancellationToken) {#changemessageflagsasync_50}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(string uniqueId, ImapMessageFlags flags, 
    long modificationSequence, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| uniqueId | String | The uid of the message |
| flags | ImapMessageFlags | The flags to be changed |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-11}

Task object, with delegate for this operation

### See Also {#see-also-11}

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(int, ImapMessageFlags, long, CancellationToken) {#changemessageflagsasync_30}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(int sequenceNumber, ImapMessageFlags flags, 
    long modificationSequence, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| sequenceNumber | Int32 | The sequence number of the message |
| flags | ImapMessageFlags | The flags to be removed |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-12}

Task object, with delegate for this operation

### See Also {#see-also-12}

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(IConnection, string, ImapMessageFlags, long, CancellationToken) {#changemessageflagsasync_22}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(IConnection connection, string uniqueId, 
    ImapMessageFlags flags, long modificationSequence, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| uniqueId | String | The uid of the message |
| flags | ImapMessageFlags | The flags to be changed |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-13}

Task object, with delegate for this operation

### See Also {#see-also-13}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(IConnection, int, ImapMessageFlags, long, CancellationToken) {#changemessageflagsasync_2}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(IConnection connection, int sequenceNumber, 
    ImapMessageFlags flags, long modificationSequence, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| sequenceNumber | Int32 | The sequence number of the message |
| flags | ImapMessageFlags | The flags to be removed |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-14}

Task object, with delegate for this operation

### See Also {#see-also-14}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(string, string, ImapMessageFlags, CancellationToken) {#changemessageflagsasync_55}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(string startUid, string endUid, ImapMessageFlags flags, 
    CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| startUid | String | The starting UID of a message list |
| endUid | String | The ending UID of a message list |
| flags | ImapMessageFlags | The flags to be changed |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-15}

Task object, with delegate for this operation

### See Also {#see-also-15}

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(int, int, ImapMessageFlags, CancellationToken) {#changemessageflagsasync_35}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(int startSequence, int endSequence, ImapMessageFlags flags, 
    CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| startSequence | Int32 | The starting sequence number of a message list |
| endSequence | Int32 | The ending sequence number of a message list |
| flags | ImapMessageFlags | The flags to be removed |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-16}

Task object, with delegate for this operation

### See Also {#see-also-16}

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(IConnection, string, string, ImapMessageFlags, CancellationToken) {#changemessageflagsasync_27}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(IConnection connection, string startUid, string endUid, 
    ImapMessageFlags flags, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| startUid | String | The starting UID of a message list |
| endUid | String | The ending UID of a message list |
| flags | ImapMessageFlags | The flags to be changed |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-17}

Task object, with delegate for this operation

### See Also {#see-also-17}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(IConnection, int, int, ImapMessageFlags, CancellationToken) {#changemessageflagsasync_7}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(IConnection connection, int startSequence, int endSequence, 
    ImapMessageFlags flags, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| startSequence | Int32 | The starting sequence number of a message list |
| endSequence | Int32 | The ending sequence number of a message list |
| flags | ImapMessageFlags | The flags to be removed |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-18}

Task object, with delegate for this operation

### See Also {#see-also-18}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(string, string, ImapMessageFlags, long, CancellationToken) {#changemessageflagsasync_54}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(string startUid, string endUid, ImapMessageFlags flags, 
    long modificationSequence, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| startUid | String | The starting UID of a message list |
| endUid | String | The ending UID of a message list |
| flags | ImapMessageFlags | The flags to be changed |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-19}

Task object, with delegate for this operation

### See Also {#see-also-19}

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(int, int, ImapMessageFlags, long, CancellationToken) {#changemessageflagsasync_34}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(int startSequence, int endSequence, ImapMessageFlags flags, 
    long modificationSequence, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| startSequence | Int32 | The starting sequence number of a message list |
| endSequence | Int32 | The ending sequence number of a message list |
| flags | ImapMessageFlags | The flags to be removed |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-20}

Task object, with delegate for this operation

### See Also {#see-also-20}

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(IConnection, string, string, ImapMessageFlags, long, CancellationToken) {#changemessageflagsasync_26}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(IConnection connection, string startUid, string endUid, 
    ImapMessageFlags flags, long modificationSequence, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| startUid | String | The starting UID of a message list |
| endUid | String | The ending UID of a message list |
| flags | ImapMessageFlags | The flags to be changed |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-21}

Task object, with delegate for this operation

### See Also {#see-also-21}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(IConnection, int, int, ImapMessageFlags, long, CancellationToken) {#changemessageflagsasync_6}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(IConnection connection, int startSequence, int endSequence, 
    ImapMessageFlags flags, long modificationSequence, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| startSequence | Int32 | The starting sequence number of a message list |
| endSequence | Int32 | The ending sequence number of a message list |
| flags | ImapMessageFlags | The flags to be removed |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-22}

Task object, with delegate for this operation

### See Also {#see-also-22}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(IEnumerable<string>, ImapMessageFlags, CancellationToken) {#changemessageflagsasync_47}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(IEnumerable<string> uidSet, ImapMessageFlags flags, 
    CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| uidSet | IEnumerable`1 | The set of UID for messages |
| flags | ImapMessageFlags | The flags to be changed |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-23}

Task object, with delegate for this operation

### See Also {#see-also-23}

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(IEnumerable<int>, ImapMessageFlags, CancellationToken) {#changemessageflagsasync_43}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(IEnumerable<int> sequenceSet, ImapMessageFlags flags, 
    CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| sequenceSet | IEnumerable`1 | The set of sequence numbers for messages |
| flags | ImapMessageFlags | The flags to be removed |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-24}

Task object, with delegate for this operation

### See Also {#see-also-24}

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(IConnection, IEnumerable<string>, ImapMessageFlags, CancellationToken) {#changemessageflagsasync_19}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(IConnection connection, IEnumerable<string> uidSet, 
    ImapMessageFlags flags, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| uidSet | IEnumerable`1 | The set of UID for messages |
| flags | ImapMessageFlags | The flags to be changed |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-25}

Task object, with delegate for this operation

### See Also {#see-also-25}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(IConnection, IEnumerable<int>, ImapMessageFlags, CancellationToken) {#changemessageflagsasync_15}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(IConnection connection, IEnumerable<int> sequenceSet, 
    ImapMessageFlags flags, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| sequenceSet | IEnumerable`1 | The set of sequence numbers for messages |
| flags | ImapMessageFlags | The flags to be removed |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-26}

Task object, with delegate for this operation

### See Also {#see-also-26}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(IEnumerable<string>, ImapMessageFlags, long, CancellationToken) {#changemessageflagsasync_46}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(IEnumerable<string> uidSet, ImapMessageFlags flags, 
    long modificationSequence, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| uidSet | IEnumerable`1 | The set of UID for messages |
| flags | ImapMessageFlags | The flags to be changed |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-27}

Task object, with delegate for this operation

### See Also {#see-also-27}

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(IEnumerable<int>, ImapMessageFlags, long, CancellationToken) {#changemessageflagsasync_42}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(IEnumerable<int> sequenceSet, ImapMessageFlags flags, 
    long modificationSequence, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| sequenceSet | IEnumerable`1 | The set of sequence numbers for messages |
| flags | ImapMessageFlags | The flags to be removed |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-28}

Task object, with delegate for this operation

### See Also {#see-also-28}

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(IConnection, IEnumerable<string>, ImapMessageFlags, long, CancellationToken) {#changemessageflagsasync_18}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(IConnection connection, IEnumerable<string> uidSet, 
    ImapMessageFlags flags, long modificationSequence, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| uidSet | IEnumerable`1 | The set of UID for messages |
| flags | ImapMessageFlags | The flags to be changed |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-29}

Task object, with delegate for this operation

### See Also {#see-also-29}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(IConnection, IEnumerable<int>, ImapMessageFlags, long, CancellationToken) {#changemessageflagsasync_14}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(IConnection connection, IEnumerable<int> sequenceSet, 
    ImapMessageFlags flags, long modificationSequence, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| sequenceSet | IEnumerable`1 | The set of sequence numbers for messages |
| flags | ImapMessageFlags | The flags to be removed |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-30}

Task object, with delegate for this operation

### See Also {#see-also-30}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(IEnumerable<ImapMessageInfo>, ImapMessageFlags, CancellationToken) {#changemessageflagsasync_39}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(IEnumerable<ImapMessageInfo> messageInfoSet, 
    ImapMessageFlags flags, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| messageInfoSet | IEnumerable`1 | The set of ImapMessageInfo |
| flags | ImapMessageFlags | The flags to be changed |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-31}

Task object, with delegate for this operation

### See Also {#see-also-31}

* class [ImapMessageInfo](../../imapmessageinfo/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(IConnection, IEnumerable<ImapMessageInfo>, ImapMessageFlags, CancellationToken) {#changemessageflagsasync_11}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(IConnection connection, 
    IEnumerable<ImapMessageInfo> messageInfoSet, ImapMessageFlags flags, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| messageInfoSet | IEnumerable`1 | The set of ImapMessageInfo |
| flags | ImapMessageFlags | The flags to be changed |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-32}

Task object, with delegate for this operation

### See Also {#see-also-32}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageInfo](../../imapmessageinfo/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(IEnumerable<ImapMessageInfo>, ImapMessageFlags, long, CancellationToken) {#changemessageflagsasync_38}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(IEnumerable<ImapMessageInfo> messageInfoSet, 
    ImapMessageFlags flags, long modificationSequence, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| messageInfoSet | IEnumerable`1 | The set of ImapMessageInfo |
| flags | ImapMessageFlags | The flags to be changed |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-33}

Task object, with delegate for this operation

### See Also {#see-also-33}

* class [ImapMessageInfo](../../imapmessageinfo/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(IConnection, IEnumerable<ImapMessageInfo>, ImapMessageFlags, long, CancellationToken) {#changemessageflagsasync_10}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(IConnection connection, 
    IEnumerable<ImapMessageInfo> messageInfoSet, ImapMessageFlags flags, long modificationSequence, 
    CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| messageInfoSet | IEnumerable`1 | The set of ImapMessageInfo |
| flags | ImapMessageFlags | The flags to be changed |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-34}

Task object, with delegate for this operation

### See Also {#see-also-34}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageInfo](../../imapmessageinfo/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(string, ImapMessageFlags) {#changemessageflagsasync_48}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(string uniqueId, ImapMessageFlags flags)
```

| Parameter | Type | Description |
| --- | --- | --- |
| uniqueId | String | The uid of the message |
| flags | ImapMessageFlags | The flags to be changed |

### Return Value {#return-value-35}

Task object, with delegate for this operation

### See Also {#see-also-35}

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(int, ImapMessageFlags) {#changemessageflagsasync_28}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(int sequenceNumber, ImapMessageFlags flags)
```

| Parameter | Type | Description |
| --- | --- | --- |
| sequenceNumber | Int32 | The sequence number of the message |
| flags | ImapMessageFlags | The flags to be removed |

### Return Value {#return-value-36}

Task object, with delegate for this operation

### See Also {#see-also-36}

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(IConnection, string, ImapMessageFlags) {#changemessageflagsasync_20}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(IConnection connection, string uniqueId, ImapMessageFlags flags)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| uniqueId | String | The uid of the message |
| flags | ImapMessageFlags | The flags to be changed |

### Return Value {#return-value-37}

Task object, with delegate for this operation

### See Also {#see-also-37}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(IConnection, int, ImapMessageFlags) {#changemessageflagsasync}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(IConnection connection, int sequenceNumber, 
    ImapMessageFlags flags)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| sequenceNumber | Int32 | The sequence number of the message |
| flags | ImapMessageFlags | The flags to be removed |

### Return Value {#return-value-38}

Task object, with delegate for this operation

### See Also {#see-also-38}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(string, ImapMessageFlags, long) {#changemessageflagsasync_49}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(string uniqueId, ImapMessageFlags flags, 
    long modificationSequence)
```

| Parameter | Type | Description |
| --- | --- | --- |
| uniqueId | String | The uid of the message |
| flags | ImapMessageFlags | The flags to be changed |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |

### Return Value {#return-value-39}

Task object, with delegate for this operation

### See Also {#see-also-39}

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(int, ImapMessageFlags, long) {#changemessageflagsasync_29}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(int sequenceNumber, ImapMessageFlags flags, 
    long modificationSequence)
```

| Parameter | Type | Description |
| --- | --- | --- |
| sequenceNumber | Int32 | The sequence number of the message |
| flags | ImapMessageFlags | The flags to be removed |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |

### Return Value {#return-value-40}

Task object, with delegate for this operation

### See Also {#see-also-40}

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(IConnection, string, ImapMessageFlags, long) {#changemessageflagsasync_21}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(IConnection connection, string uniqueId, 
    ImapMessageFlags flags, long modificationSequence)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| uniqueId | String | The uid of the message |
| flags | ImapMessageFlags | The flags to be changed |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |

### Return Value {#return-value-41}

Task object, with delegate for this operation

### See Also {#see-also-41}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(IConnection, int, ImapMessageFlags, long) {#changemessageflagsasync_1}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(IConnection connection, int sequenceNumber, 
    ImapMessageFlags flags, long modificationSequence)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| sequenceNumber | Int32 | The sequence number of the message |
| flags | ImapMessageFlags | The flags to be removed |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |

### Return Value {#return-value-42}

Task object, with delegate for this operation

### See Also {#see-also-42}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(string, string, ImapMessageFlags) {#changemessageflagsasync_52}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(string startUid, string endUid, ImapMessageFlags flags)
```

| Parameter | Type | Description |
| --- | --- | --- |
| startUid | String | The starting UID of a message list |
| endUid | String | The ending UID of a message list |
| flags | ImapMessageFlags | The flags to be changed |

### Return Value {#return-value-43}

Task object, with delegate for this operation

### See Also {#see-also-43}

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(int, int, ImapMessageFlags) {#changemessageflagsasync_32}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(int startSequence, int endSequence, ImapMessageFlags flags)
```

| Parameter | Type | Description |
| --- | --- | --- |
| startSequence | Int32 | The starting sequence number of a message list |
| endSequence | Int32 | The ending sequence number of a message list |
| flags | ImapMessageFlags | The flags to be removed |

### Return Value {#return-value-44}

Task object, with delegate for this operation

### See Also {#see-also-44}

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(IConnection, string, string, ImapMessageFlags) {#changemessageflagsasync_24}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(IConnection connection, string startUid, string endUid, 
    ImapMessageFlags flags)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| startUid | String | The starting UID of a message list |
| endUid | String | The ending UID of a message list |
| flags | ImapMessageFlags | The flags to be changed |

### Return Value {#return-value-45}

Task object, with delegate for this operation

### See Also {#see-also-45}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(IConnection, int, int, ImapMessageFlags) {#changemessageflagsasync_4}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(IConnection connection, int startSequence, int endSequence, 
    ImapMessageFlags flags)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| startSequence | Int32 | The starting sequence number of a message list |
| endSequence | Int32 | The ending sequence number of a message list |
| flags | ImapMessageFlags | The flags to be removed |

### Return Value {#return-value-46}

Task object, with delegate for this operation

### See Also {#see-also-46}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(string, string, ImapMessageFlags, long) {#changemessageflagsasync_53}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(string startUid, string endUid, ImapMessageFlags flags, 
    long modificationSequence)
```

| Parameter | Type | Description |
| --- | --- | --- |
| startUid | String | The starting UID of a message list |
| endUid | String | The ending UID of a message list |
| flags | ImapMessageFlags | The flags to be changed |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |

### Return Value {#return-value-47}

Task object, with delegate for this operation

### See Also {#see-also-47}

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(int, int, ImapMessageFlags, long) {#changemessageflagsasync_33}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(int startSequence, int endSequence, ImapMessageFlags flags, 
    long modificationSequence)
```

| Parameter | Type | Description |
| --- | --- | --- |
| startSequence | Int32 | The starting sequence number of a message list |
| endSequence | Int32 | The ending sequence number of a message list |
| flags | ImapMessageFlags | The flags to be removed |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |

### Return Value {#return-value-48}

Task object, with delegate for this operation

### See Also {#see-also-48}

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(IConnection, string, string, ImapMessageFlags, long) {#changemessageflagsasync_25}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(IConnection connection, string startUid, string endUid, 
    ImapMessageFlags flags, long modificationSequence)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| startUid | String | The starting UID of a message list |
| endUid | String | The ending UID of a message list |
| flags | ImapMessageFlags | The flags to be changed |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |

### Return Value {#return-value-49}

Task object, with delegate for this operation

### See Also {#see-also-49}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(IConnection, int, int, ImapMessageFlags, long) {#changemessageflagsasync_5}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(IConnection connection, int startSequence, int endSequence, 
    ImapMessageFlags flags, long modificationSequence)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| startSequence | Int32 | The starting sequence number of a message list |
| endSequence | Int32 | The ending sequence number of a message list |
| flags | ImapMessageFlags | The flags to be removed |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |

### Return Value {#return-value-50}

Task object, with delegate for this operation

### See Also {#see-also-50}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(IEnumerable<string>, ImapMessageFlags) {#changemessageflagsasync_44}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(IEnumerable<string> uidSet, ImapMessageFlags flags)
```

| Parameter | Type | Description |
| --- | --- | --- |
| uidSet | IEnumerable`1 | The set of UID for messages |
| flags | ImapMessageFlags | The flags to be changed |

### Return Value {#return-value-51}

Task object, with delegate for this operation

### See Also {#see-also-51}

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(IEnumerable<int>, ImapMessageFlags) {#changemessageflagsasync_40}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(IEnumerable<int> sequenceSet, ImapMessageFlags flags)
```

| Parameter | Type | Description |
| --- | --- | --- |
| sequenceSet | IEnumerable`1 | The set of sequence numbers for messages |
| flags | ImapMessageFlags | The flags to be removed |

### Return Value {#return-value-52}

Task object, with delegate for this operation

### See Also {#see-also-52}

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(IConnection, IEnumerable<string>, ImapMessageFlags) {#changemessageflagsasync_16}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(IConnection connection, IEnumerable<string> uidSet, 
    ImapMessageFlags flags)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| uidSet | IEnumerable`1 | The set of UID for messages |
| flags | ImapMessageFlags | The flags to be changed |

### Return Value {#return-value-53}

Task object, with delegate for this operation

### See Also {#see-also-53}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(IConnection, IEnumerable<int>, ImapMessageFlags) {#changemessageflagsasync_12}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(IConnection connection, IEnumerable<int> sequenceSet, 
    ImapMessageFlags flags)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| sequenceSet | IEnumerable`1 | The set of sequence numbers for messages |
| flags | ImapMessageFlags | The flags to be removed |

### Return Value {#return-value-54}

Task object, with delegate for this operation

### See Also {#see-also-54}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessageFlagsAsync(IEnumerable<string>, ImapMessageFlags, long) {#changemessageflagsasync_45}

Changes the flags of the message

```csharp
public Task ChangeMessageFlagsAsync(IEnumerable<string> uidSet, ImapMessageFlags flags, 
    long modificationSequence)
```

| Parameter | Type | Description |
| --- | --- | --- |
| uidSet | IEnumerable`1 | The set of UID for messages |
| flags | ImapMessageFlags | The flags to be changed |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |

### Return Value {#return-value-55}

Task object, with delegate for this operation

### See Also {#see-also-55}

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)
