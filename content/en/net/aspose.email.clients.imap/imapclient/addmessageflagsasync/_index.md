---
title: "ImapClient.AddMessageFlagsAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "ImapClient method. Adds the flags of the message"
type: docs
url: "/net/aspose.email.clients.imap/imapclient/addmessageflagsasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.imap/imapclient/addmessageflagsasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:12:51+00:00"
---
## AddMessageFlagsAsync(int, int, ImapMessageFlags, CancellationToken) {#addmessageflagsasync_35}

Adds the flags of the message

```csharp
public Task AddMessageFlagsAsync(int startSequence, int endSequence, ImapMessageFlags flags, 
    CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| startSequence | Int32 | The starting sequence number of a message list |
| endSequence | Int32 | The ending sequence number of a message list |
| flags | ImapMessageFlags | The flags to be removed |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value}

Task object, with delegate for this operation

### See Also {#see-also}

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IConnection, string, string, ImapMessageFlags, CancellationToken) {#addmessageflagsasync_27}

Adds the flags of the message

```csharp
public Task AddMessageFlagsAsync(IConnection connection, string startUid, string endUid, 
    ImapMessageFlags flags, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| startUid | String | The starting UID of a message list |
| endUid | String | The ending UID of a message list |
| flags | ImapMessageFlags | The flags to be changed |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-1}

Task object, with delegate for this operation

### See Also {#see-also-1}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IConnection, int, int, ImapMessageFlags, CancellationToken) {#addmessageflagsasync_7}

Adds the flags of the message

```csharp
public Task AddMessageFlagsAsync(IConnection connection, int startSequence, int endSequence, 
    ImapMessageFlags flags, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| startSequence | Int32 | The starting sequence number of a message list |
| endSequence | Int32 | The ending sequence number of a message list |
| flags | ImapMessageFlags | The flags to be removed |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-2}

Task object, with delegate for this operation

### See Also {#see-also-2}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(string, string, ImapMessageFlags, long, CancellationToken) {#addmessageflagsasync_54}

Adds the flags of the message

```csharp
public Task AddMessageFlagsAsync(string startUid, string endUid, ImapMessageFlags flags, 
    long modificationSequence, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| startUid | String | The starting UID of a message list |
| endUid | String | The ending UID of a message list |
| flags | ImapMessageFlags | The flags to be changed |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-3}

Task object, with delegate for this operation

### See Also {#see-also-3}

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(int, int, ImapMessageFlags, long, CancellationToken) {#addmessageflagsasync_34}

Adds the flags of the message

```csharp
public Task AddMessageFlagsAsync(int startSequence, int endSequence, ImapMessageFlags flags, 
    long modificationSequence, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| startSequence | Int32 | The starting sequence number of a message list |
| endSequence | Int32 | The ending sequence number of a message list |
| flags | ImapMessageFlags | The flags to be removed |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-4}

Task object, with delegate for this operation

### See Also {#see-also-4}

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IConnection, string, string, ImapMessageFlags, long, CancellationToken) {#addmessageflagsasync_26}

Adds the flags of the message

```csharp
public Task AddMessageFlagsAsync(IConnection connection, string startUid, string endUid, 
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

### Return Value {#return-value-5}

Task object, with delegate for this operation

### See Also {#see-also-5}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IConnection, int, int, ImapMessageFlags, long, CancellationToken) {#addmessageflagsasync_6}

Adds the flags of the message

```csharp
public Task AddMessageFlagsAsync(IConnection connection, int startSequence, int endSequence, 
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

### Return Value {#return-value-6}

Task object, with delegate for this operation

### See Also {#see-also-6}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IEnumerable<string>, ImapMessageFlags, CancellationToken) {#addmessageflagsasync_47}

Adds the flags of the message

```csharp
public Task AddMessageFlagsAsync(IEnumerable<string> uidSet, ImapMessageFlags flags, 
    CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| uidSet | IEnumerable`1 | The set of UID for messages |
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

## AddMessageFlagsAsync(IEnumerable<int>, ImapMessageFlags, CancellationToken) {#addmessageflagsasync_43}

Adds the flags of the message

```csharp
public Task AddMessageFlagsAsync(IEnumerable<int> sequenceSet, ImapMessageFlags flags, 
    CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| sequenceSet | IEnumerable`1 | The set of sequence numbers for messages |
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

## AddMessageFlagsAsync(IConnection, IEnumerable<string>, ImapMessageFlags, CancellationToken) {#addmessageflagsasync_19}

Adds the flags of the message

```csharp
public Task AddMessageFlagsAsync(IConnection connection, IEnumerable<string> uidSet, 
    ImapMessageFlags flags, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| uidSet | IEnumerable`1 | The set of UID for messages |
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

## AddMessageFlagsAsync(IConnection, IEnumerable<int>, ImapMessageFlags, CancellationToken) {#addmessageflagsasync_15}

Adds the flags of the message

```csharp
public Task AddMessageFlagsAsync(IConnection connection, IEnumerable<int> sequenceSet, 
    ImapMessageFlags flags, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| sequenceSet | IEnumerable`1 | The set of sequence numbers for messages |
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

## AddMessageFlagsAsync(IEnumerable<string>, ImapMessageFlags, long, CancellationToken) {#addmessageflagsasync_46}

Adds the flags of the message

```csharp
public Task AddMessageFlagsAsync(IEnumerable<string> uidSet, ImapMessageFlags flags, 
    long modificationSequence, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| uidSet | IEnumerable`1 | The set of UID for messages |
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

## AddMessageFlagsAsync(IEnumerable<int>, ImapMessageFlags, long, CancellationToken) {#addmessageflagsasync_42}

Adds the flags of the message

```csharp
public Task AddMessageFlagsAsync(IEnumerable<int> sequenceSet, ImapMessageFlags flags, 
    long modificationSequence, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| sequenceSet | IEnumerable`1 | The set of sequence numbers for messages |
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

## AddMessageFlagsAsync(IConnection, IEnumerable<string>, ImapMessageFlags, long, CancellationToken) {#addmessageflagsasync_18}

Adds the flags of the message

```csharp
public Task AddMessageFlagsAsync(IConnection connection, IEnumerable<string> uidSet, 
    ImapMessageFlags flags, long modificationSequence, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| uidSet | IEnumerable`1 | The set of UID for messages |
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

## AddMessageFlagsAsync(IConnection, IEnumerable<int>, ImapMessageFlags, long, CancellationToken) {#addmessageflagsasync_14}

Adds the flags of the message

```csharp
public Task AddMessageFlagsAsync(IConnection connection, IEnumerable<int> sequenceSet, 
    ImapMessageFlags flags, long modificationSequence, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| sequenceSet | IEnumerable`1 | The set of sequence numbers for messages |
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

## AddMessageFlagsAsync(IEnumerable<ImapMessageInfo>, ImapMessageFlags, CancellationToken) {#addmessageflagsasync_39}

Adds the flags of the message

```csharp
public Task AddMessageFlagsAsync(IEnumerable<ImapMessageInfo> messageInfoSet, 
    ImapMessageFlags flags, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| messageInfoSet | IEnumerable`1 | The set of ImapMessageInfo |
| flags | ImapMessageFlags | The flags to be changed |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-15}

Task object, with delegate for this operation

### See Also {#see-also-15}

* class [ImapMessageInfo](../../imapmessageinfo/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IConnection, IEnumerable<ImapMessageInfo>, ImapMessageFlags, CancellationToken) {#addmessageflagsasync_11}

Adds the flags of the message

```csharp
public Task AddMessageFlagsAsync(IConnection connection, 
    IEnumerable<ImapMessageInfo> messageInfoSet, ImapMessageFlags flags, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| messageInfoSet | IEnumerable`1 | The set of ImapMessageInfo |
| flags | ImapMessageFlags | The flags to be changed |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-16}

Task object, with delegate for this operation

### See Also {#see-also-16}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageInfo](../../imapmessageinfo/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IEnumerable<ImapMessageInfo>, ImapMessageFlags, long, CancellationToken) {#addmessageflagsasync_38}

Adds the flags of the message

```csharp
public Task AddMessageFlagsAsync(IEnumerable<ImapMessageInfo> messageInfoSet, 
    ImapMessageFlags flags, long modificationSequence, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| messageInfoSet | IEnumerable`1 | The set of ImapMessageInfo |
| flags | ImapMessageFlags | The flags to be changed |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-17}

Task object, with delegate for this operation

### See Also {#see-also-17}

* class [ImapMessageInfo](../../imapmessageinfo/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IConnection, IEnumerable<ImapMessageInfo>, ImapMessageFlags, long, CancellationToken) {#addmessageflagsasync_10}

Adds the flags of the message

```csharp
public Task AddMessageFlagsAsync(IConnection connection, 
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

### Return Value {#return-value-18}

Task object, with delegate for this operation

### See Also {#see-also-18}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageInfo](../../imapmessageinfo/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IConnection, int, ImapMessageFlags) {#addmessageflagsasync}

Adds the flags to the message

```csharp
public Task AddMessageFlagsAsync(IConnection connection, int sequenceNumber, ImapMessageFlags flags)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| sequenceNumber | Int32 | The sequence number of the message |
| flags | ImapMessageFlags | The flags to be added |

### Return Value {#return-value-19}

Task object, with delegate for this operation

### See Also {#see-also-19}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IConnection, string, ImapMessageFlags) {#addmessageflagsasync_20}

Adds the flags to the message

```csharp
public Task AddMessageFlagsAsync(IConnection connection, string uniqueId, ImapMessageFlags flags)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| uniqueId | String | Unique identifier of a message |
| flags | ImapMessageFlags | The flags to be added |

### Return Value {#return-value-20}

Task object, with delegate for this operation

### See Also {#see-also-20}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(int, ImapMessageFlags) {#addmessageflagsasync_28}

Adds the flags to the message

```csharp
public Task AddMessageFlagsAsync(int sequenceNumber, ImapMessageFlags flags)
```

| Parameter | Type | Description |
| --- | --- | --- |
| sequenceNumber | Int32 | The sequence number of the message |
| flags | ImapMessageFlags | The flags to be added |

### Return Value {#return-value-21}

Task object, with delegate for this operation

### See Also {#see-also-21}

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(string, ImapMessageFlags) {#addmessageflagsasync_48}

Adds the flags to the message

```csharp
public Task AddMessageFlagsAsync(string uniqueId, ImapMessageFlags flags)
```

| Parameter | Type | Description |
| --- | --- | --- |
| uniqueId | String | Unique identifier of a message |
| flags | ImapMessageFlags | The flags to be added |

### Return Value {#return-value-22}

Task object, with delegate for this operation

### See Also {#see-also-22}

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IConnection, int, ImapMessageFlags, long) {#addmessageflagsasync_1}

Adds the flags to the message

```csharp
public Task AddMessageFlagsAsync(IConnection connection, int sequenceNumber, 
    ImapMessageFlags flags, long modificationSequence)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| sequenceNumber | Int32 | The sequence number of the message |
| flags | ImapMessageFlags | The flags to be added |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |

### Return Value {#return-value-23}

Task object, with delegate for this operation

### See Also {#see-also-23}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IConnection, string, ImapMessageFlags, long) {#addmessageflagsasync_21}

Adds the flags to the message

```csharp
public Task AddMessageFlagsAsync(IConnection connection, string uniqueId, ImapMessageFlags flags, 
    long modificationSequence)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| uniqueId | String | Unique identifier of a message |
| flags | ImapMessageFlags | The flags to be added |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |

### Return Value {#return-value-24}

Task object, with delegate for this operation

### See Also {#see-also-24}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(int, ImapMessageFlags, long) {#addmessageflagsasync_29}

Adds the flags to the message

```csharp
public Task AddMessageFlagsAsync(int sequenceNumber, ImapMessageFlags flags, 
    long modificationSequence)
```

| Parameter | Type | Description |
| --- | --- | --- |
| sequenceNumber | Int32 | The sequence number of the message |
| flags | ImapMessageFlags | The flags to be added |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |

### Return Value {#return-value-25}

Task object, with delegate for this operation

### See Also {#see-also-25}

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(string, ImapMessageFlags, long) {#addmessageflagsasync_49}

Adds the flags to the message

```csharp
public Task AddMessageFlagsAsync(string uniqueId, ImapMessageFlags flags, long modificationSequence)
```

| Parameter | Type | Description |
| --- | --- | --- |
| uniqueId | String | Unique identifier of a message |
| flags | ImapMessageFlags | The flags to be added |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |

### Return Value {#return-value-26}

Task object, with delegate for this operation

### See Also {#see-also-26}

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(string, string, ImapMessageFlags) {#addmessageflagsasync_52}

Adds the flags of the message

```csharp
public Task AddMessageFlagsAsync(string startUid, string endUid, ImapMessageFlags flags)
```

| Parameter | Type | Description |
| --- | --- | --- |
| startUid | String | The starting UID of a message list |
| endUid | String | The ending UID of a message list |
| flags | ImapMessageFlags | The flags to be changed |

### Return Value {#return-value-27}

Task object, with delegate for this operation

### See Also {#see-also-27}

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(int, int, ImapMessageFlags) {#addmessageflagsasync_32}

Adds the flags of the message

```csharp
public Task AddMessageFlagsAsync(int startSequence, int endSequence, ImapMessageFlags flags)
```

| Parameter | Type | Description |
| --- | --- | --- |
| startSequence | Int32 | The starting sequence number of a message list |
| endSequence | Int32 | The ending sequence number of a message list |
| flags | ImapMessageFlags | The flags to be removed |

### Return Value {#return-value-28}

Task object, with delegate for this operation

### See Also {#see-also-28}

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IConnection, string, string, ImapMessageFlags) {#addmessageflagsasync_24}

Adds the flags of the message

```csharp
public Task AddMessageFlagsAsync(IConnection connection, string startUid, string endUid, 
    ImapMessageFlags flags)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| startUid | String | The starting UID of a message list |
| endUid | String | The ending UID of a message list |
| flags | ImapMessageFlags | The flags to be changed |

### Return Value {#return-value-29}

Task object, with delegate for this operation

### See Also {#see-also-29}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IConnection, int, int, ImapMessageFlags) {#addmessageflagsasync_4}

Adds the flags of the message

```csharp
public Task AddMessageFlagsAsync(IConnection connection, int startSequence, int endSequence, 
    ImapMessageFlags flags)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| startSequence | Int32 | The starting sequence number of a message list |
| endSequence | Int32 | The ending sequence number of a message list |
| flags | ImapMessageFlags | The flags to be removed |

### Return Value {#return-value-30}

Task object, with delegate for this operation

### See Also {#see-also-30}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(string, string, ImapMessageFlags, long) {#addmessageflagsasync_53}

Adds the flags of the message

```csharp
public Task AddMessageFlagsAsync(string startUid, string endUid, ImapMessageFlags flags, 
    long modificationSequence)
```

| Parameter | Type | Description |
| --- | --- | --- |
| startUid | String | The starting UID of a message list |
| endUid | String | The ending UID of a message list |
| flags | ImapMessageFlags | The flags to be changed |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |

### Return Value {#return-value-31}

Task object, with delegate for this operation

### See Also {#see-also-31}

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(int, int, ImapMessageFlags, long) {#addmessageflagsasync_33}

Adds the flags of the message

```csharp
public Task AddMessageFlagsAsync(int startSequence, int endSequence, ImapMessageFlags flags, 
    long modificationSequence)
```

| Parameter | Type | Description |
| --- | --- | --- |
| startSequence | Int32 | The starting sequence number of a message list |
| endSequence | Int32 | The ending sequence number of a message list |
| flags | ImapMessageFlags | The flags to be removed |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |

### Return Value {#return-value-32}

Task object, with delegate for this operation

### See Also {#see-also-32}

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IConnection, string, string, ImapMessageFlags, long) {#addmessageflagsasync_25}

Adds the flags of the message

```csharp
public Task AddMessageFlagsAsync(IConnection connection, string startUid, string endUid, 
    ImapMessageFlags flags, long modificationSequence)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| startUid | String | The starting UID of a message list |
| endUid | String | The ending UID of a message list |
| flags | ImapMessageFlags | The flags to be changed |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |

### Return Value {#return-value-33}

Task object, with delegate for this operation

### See Also {#see-also-33}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IConnection, int, int, ImapMessageFlags, long) {#addmessageflagsasync_5}

Adds the flags of the message

```csharp
public Task AddMessageFlagsAsync(IConnection connection, int startSequence, int endSequence, 
    ImapMessageFlags flags, long modificationSequence)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| startSequence | Int32 | The starting sequence number of a message list |
| endSequence | Int32 | The ending sequence number of a message list |
| flags | ImapMessageFlags | The flags to be removed |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |

### Return Value {#return-value-34}

Task object, with delegate for this operation

### See Also {#see-also-34}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IEnumerable<string>, ImapMessageFlags) {#addmessageflagsasync_44}

Adds the flags of the message

```csharp
public Task AddMessageFlagsAsync(IEnumerable<string> uidSet, ImapMessageFlags flags)
```

| Parameter | Type | Description |
| --- | --- | --- |
| uidSet | IEnumerable`1 | The set of UID for messages |
| flags | ImapMessageFlags | The flags to be changed |

### Return Value {#return-value-35}

Task object, with delegate for this operation

### See Also {#see-also-35}

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IEnumerable<int>, ImapMessageFlags) {#addmessageflagsasync_40}

Adds the flags of the message

```csharp
public Task AddMessageFlagsAsync(IEnumerable<int> sequenceSet, ImapMessageFlags flags)
```

| Parameter | Type | Description |
| --- | --- | --- |
| sequenceSet | IEnumerable`1 | The set of sequence numbers for messages |
| flags | ImapMessageFlags | The flags to be removed |

### Return Value {#return-value-36}

Task object, with delegate for this operation

### See Also {#see-also-36}

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IConnection, IEnumerable<string>, ImapMessageFlags) {#addmessageflagsasync_16}

Adds the flags of the message

```csharp
public Task AddMessageFlagsAsync(IConnection connection, IEnumerable<string> uidSet, 
    ImapMessageFlags flags)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| uidSet | IEnumerable`1 | The set of UID for messages |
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

## AddMessageFlagsAsync(IConnection, IEnumerable<int>, ImapMessageFlags) {#addmessageflagsasync_12}

Adds the flags of the message

```csharp
public Task AddMessageFlagsAsync(IConnection connection, IEnumerable<int> sequenceSet, 
    ImapMessageFlags flags)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| sequenceSet | IEnumerable`1 | The set of sequence numbers for messages |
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

## AddMessageFlagsAsync(IEnumerable<string>, ImapMessageFlags, long) {#addmessageflagsasync_45}

Adds the flags of the message

```csharp
public Task AddMessageFlagsAsync(IEnumerable<string> uidSet, ImapMessageFlags flags, 
    long modificationSequence)
```

| Parameter | Type | Description |
| --- | --- | --- |
| uidSet | IEnumerable`1 | The set of UID for messages |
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

## AddMessageFlagsAsync(IEnumerable<int>, ImapMessageFlags, long) {#addmessageflagsasync_41}

Adds the flags of the message

```csharp
public Task AddMessageFlagsAsync(IEnumerable<int> sequenceSet, ImapMessageFlags flags, 
    long modificationSequence)
```

| Parameter | Type | Description |
| --- | --- | --- |
| sequenceSet | IEnumerable`1 | The set of sequence numbers for messages |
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

## AddMessageFlagsAsync(IConnection, IEnumerable<string>, ImapMessageFlags, long) {#addmessageflagsasync_17}

Adds the flags of the message

```csharp
public Task AddMessageFlagsAsync(IConnection connection, IEnumerable<string> uidSet, 
    ImapMessageFlags flags, long modificationSequence)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| uidSet | IEnumerable`1 | The set of UID for messages |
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

## AddMessageFlagsAsync(IConnection, IEnumerable<int>, ImapMessageFlags, long) {#addmessageflagsasync_13}

Adds the flags of the message

```csharp
public Task AddMessageFlagsAsync(IConnection connection, IEnumerable<int> sequenceSet, 
    ImapMessageFlags flags, long modificationSequence)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| sequenceSet | IEnumerable`1 | The set of sequence numbers for messages |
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

## AddMessageFlagsAsync(IEnumerable<ImapMessageInfo>, ImapMessageFlags) {#addmessageflagsasync_36}

Adds the flags of the message

```csharp
public Task AddMessageFlagsAsync(IEnumerable<ImapMessageInfo> messageInfoSet, 
    ImapMessageFlags flags)
```

| Parameter | Type | Description |
| --- | --- | --- |
| messageInfoSet | IEnumerable`1 | The set of ImapMessageInfo |
| flags | ImapMessageFlags | The flags to be changed |

### Return Value {#return-value-43}

Task object, with delegate for this operation

### See Also {#see-also-43}

* class [ImapMessageInfo](../../imapmessageinfo/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IConnection, IEnumerable<ImapMessageInfo>, ImapMessageFlags) {#addmessageflagsasync_8}

Adds the flags of the message

```csharp
public Task AddMessageFlagsAsync(IConnection connection, 
    IEnumerable<ImapMessageInfo> messageInfoSet, ImapMessageFlags flags)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| messageInfoSet | IEnumerable`1 | The set of ImapMessageInfo |
| flags | ImapMessageFlags | The flags to be changed |

### Return Value {#return-value-44}

Task object, with delegate for this operation

### See Also {#see-also-44}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageInfo](../../imapmessageinfo/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IEnumerable<ImapMessageInfo>, ImapMessageFlags, long) {#addmessageflagsasync_37}

Adds the flags of the message

```csharp
public Task AddMessageFlagsAsync(IEnumerable<ImapMessageInfo> messageInfoSet, 
    ImapMessageFlags flags, long modificationSequence)
```

| Parameter | Type | Description |
| --- | --- | --- |
| messageInfoSet | IEnumerable`1 | The set of ImapMessageInfo |
| flags | ImapMessageFlags | The flags to be changed |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |

### Return Value {#return-value-45}

Task object, with delegate for this operation

### See Also {#see-also-45}

* class [ImapMessageInfo](../../imapmessageinfo/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IConnection, IEnumerable<ImapMessageInfo>, ImapMessageFlags, long) {#addmessageflagsasync_9}

Adds the flags of the message

```csharp
public Task AddMessageFlagsAsync(IConnection connection, 
    IEnumerable<ImapMessageInfo> messageInfoSet, ImapMessageFlags flags, long modificationSequence)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| messageInfoSet | IEnumerable`1 | The set of ImapMessageInfo |
| flags | ImapMessageFlags | The flags to be changed |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |

### Return Value {#return-value-46}

Task object, with delegate for this operation

### See Also {#see-also-46}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageInfo](../../imapmessageinfo/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IConnection, int, ImapMessageFlags, CancellationToken) {#addmessageflagsasync_3}

Adds the flags to the message

```csharp
public Task AddMessageFlagsAsync(IConnection connection, int sequenceNumber, 
    ImapMessageFlags flags, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| sequenceNumber | Int32 | The sequence number of the message |
| flags | ImapMessageFlags | The flags to be added |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-47}

Task object, with delegate for this operation

### See Also {#see-also-47}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IConnection, string, ImapMessageFlags, CancellationToken) {#addmessageflagsasync_23}

Adds the flags to the message

```csharp
public Task AddMessageFlagsAsync(IConnection connection, string uniqueId, ImapMessageFlags flags, 
    CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| uniqueId | String | Unique identifier of a message |
| flags | ImapMessageFlags | The flags to be added |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-48}

Task object, with delegate for this operation

### See Also {#see-also-48}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(int, ImapMessageFlags, CancellationToken) {#addmessageflagsasync_31}

Adds the flags to the message

```csharp
public Task AddMessageFlagsAsync(int sequenceNumber, ImapMessageFlags flags, 
    CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| sequenceNumber | Int32 | The sequence number of the message |
| flags | ImapMessageFlags | The flags to be added |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-49}

Task object, with delegate for this operation

### See Also {#see-also-49}

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(string, ImapMessageFlags, CancellationToken) {#addmessageflagsasync_51}

Adds the flags to the message

```csharp
public Task AddMessageFlagsAsync(string uniqueId, ImapMessageFlags flags, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| uniqueId | String | Unique identifier of a message |
| flags | ImapMessageFlags | The flags to be added |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-50}

Task object, with delegate for this operation

### See Also {#see-also-50}

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IConnection, int, ImapMessageFlags, long, CancellationToken) {#addmessageflagsasync_2}

Adds the flags to the message

```csharp
public Task AddMessageFlagsAsync(IConnection connection, int sequenceNumber, 
    ImapMessageFlags flags, long modificationSequence, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| sequenceNumber | Int32 | The sequence number of the message |
| flags | ImapMessageFlags | The flags to be added |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-51}

Task object, with delegate for this operation

### See Also {#see-also-51}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IConnection, string, ImapMessageFlags, long, CancellationToken) {#addmessageflagsasync_22}

Adds the flags to the message

```csharp
public Task AddMessageFlagsAsync(IConnection connection, string uniqueId, ImapMessageFlags flags, 
    long modificationSequence, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| uniqueId | String | Unique identifier of a message |
| flags | ImapMessageFlags | The flags to be added |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-52}

Task object, with delegate for this operation

### See Also {#see-also-52}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(int, ImapMessageFlags, long, CancellationToken) {#addmessageflagsasync_30}

Adds the flags to the message

```csharp
public Task AddMessageFlagsAsync(int sequenceNumber, ImapMessageFlags flags, 
    long modificationSequence, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| sequenceNumber | Int32 | The sequence number of the message |
| flags | ImapMessageFlags | The flags to be added |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-53}

Task object, with delegate for this operation

### See Also {#see-also-53}

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(string, ImapMessageFlags, long, CancellationToken) {#addmessageflagsasync_50}

Adds the flags to the message

```csharp
public Task AddMessageFlagsAsync(string uniqueId, ImapMessageFlags flags, 
    long modificationSequence, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| uniqueId | String | Unique identifier of a message |
| flags | ImapMessageFlags | The flags to be added |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-54}

Task object, with delegate for this operation

### See Also {#see-also-54}

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(string, string, ImapMessageFlags, CancellationToken) {#addmessageflagsasync_55}

Adds the flags of the message

```csharp
public Task AddMessageFlagsAsync(string startUid, string endUid, ImapMessageFlags flags, 
    CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| startUid | String | The starting UID of a message list |
| endUid | String | The ending UID of a message list |
| flags | ImapMessageFlags | The flags to be changed |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-55}

Task object, with delegate for this operation

### See Also {#see-also-55}

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)
