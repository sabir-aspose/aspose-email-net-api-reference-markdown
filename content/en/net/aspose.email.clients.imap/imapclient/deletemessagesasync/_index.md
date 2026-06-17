---
title: "ImapClient.DeleteMessagesAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "ImapClient method. Marks a message with the specified unique identifier as deleted"
type: docs
url: "/net/aspose.email.clients.imap/imapclient/deletemessagesasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.imap/imapclient/deletemessagesasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:13:23+00:00"
---
## DeleteMessagesAsync(IConnection, IEnumerable<string>, long) {#deletemessagesasync_19}

Marks a message with the specified unique identifier as deleted

```csharp
public Task DeleteMessagesAsync(IConnection connection, IEnumerable<string> uidSet, 
    long modificationSequence)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| uidSet | IEnumerable`1 | The set of UID for messages |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |

### Return Value {#return-value}

Task object, with delegate for this operation

### See Also {#see-also}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(IEnumerable<int>, long) {#deletemessagesasync_45}

Marks a message with the specified sequence number as deleted

```csharp
public Task DeleteMessagesAsync(IEnumerable<int> sequenceSet, long modificationSequence)
```

| Parameter | Type | Description |
| --- | --- | --- |
| sequenceSet | IEnumerable`1 | The set of sequence numbers for messages |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |

### Return Value {#return-value-1}

Task object, with delegate for this operation

### See Also {#see-also-1}

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(IEnumerable<string>, long) {#deletemessagesasync_51}

Marks a message with the specified unique identifier as deleted

```csharp
public Task DeleteMessagesAsync(IEnumerable<string> uidSet, long modificationSequence)
```

| Parameter | Type | Description |
| --- | --- | --- |
| uidSet | IEnumerable`1 | The set of UID for messages |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |

### Return Value {#return-value-2}

Task object, with delegate for this operation

### See Also {#see-also-2}

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(IEnumerable<string>, bool) {#deletemessagesasync_49}

Marks a message with the specified unique identifier as deleted and commits the deletions if user specifies this. This method works only if server supports UIDPLUS extension. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315)

```csharp
public Task DeleteMessagesAsync(IEnumerable<string> uidSet, bool commitNow)
```

| Parameter | Type | Description |
| --- | --- | --- |
| uidSet | IEnumerable`1 | The set of UID for messages |
| commitNow | Boolean | Defines whether message must be commited now. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315) |

### Return Value {#return-value-3}

Task object, with delegate for this operation

### See Also {#see-also-3}

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(IConnection, IEnumerable<string>, bool) {#deletemessagesasync_17}

Marks a message with the specified unique identifier as deleted and commits the deletions if user specifies this. This method works only if server supports UIDPLUS extension. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315)

```csharp
public Task DeleteMessagesAsync(IConnection connection, IEnumerable<string> uidSet, bool commitNow)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| uidSet | IEnumerable`1 | The set of UID for messages |
| commitNow | Boolean | Defines whether message must be commited now. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315) |

### Return Value {#return-value-4}

Task object, with delegate for this operation

### See Also {#see-also-4}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(IEnumerable<string>, long, bool) {#deletemessagesasync_52}

Marks a message with the specified unique identifier as deleted and commits the deletions if user specifies this. This method works only if server supports UIDPLUS extension. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315)

```csharp
public Task DeleteMessagesAsync(IEnumerable<string> uidSet, long modificationSequence, 
    bool commitNow)
```

| Parameter | Type | Description |
| --- | --- | --- |
| uidSet | IEnumerable`1 | The set of UID for messages |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |
| commitNow | Boolean | Defines whether message must be commited now. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315) |

### Return Value {#return-value-5}

Task object, with delegate for this operation

### See Also {#see-also-5}

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(IConnection, IEnumerable<string>, long, bool) {#deletemessagesasync_20}

Marks a message with the specified unique identifier as deleted and commits the deletions if user specifies this. This method works only if server supports UIDPLUS extension. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315)

```csharp
public Task DeleteMessagesAsync(IConnection connection, IEnumerable<string> uidSet, 
    long modificationSequence, bool commitNow)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| uidSet | IEnumerable`1 | The set of UID for messages |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |
| commitNow | Boolean | Defines whether message must be commited now. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315) |

### Return Value {#return-value-6}

Task object, with delegate for this operation

### See Also {#see-also-6}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(IConnection, int, int) {#deletemessagesasync}

Marks a message with the specified sequence number as deleted

```csharp
public Task DeleteMessagesAsync(IConnection connection, int startSequence, int endSequence)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| startSequence | Int32 | The starting sequence number of a message list |
| endSequence | Int32 | The ending sequence number of a message list |

### Return Value {#return-value-7}

Task object, with delegate for this operation

### See Also {#see-also-7}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(IConnection, string, string) {#deletemessagesasync_24}

Marks a message with the specified sequence number as deleted

```csharp
public Task DeleteMessagesAsync(IConnection connection, string startUid, string endUid)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| startUid | String | The starting UID of a message list |
| endUid | String | The ending UID of a message list |

### Return Value {#return-value-8}

Task object, with delegate for this operation

### See Also {#see-also-8}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(int, int) {#deletemessagesasync_32}

Marks a message with the specified sequence number as deleted

```csharp
public Task DeleteMessagesAsync(int startSequence, int endSequence)
```

| Parameter | Type | Description |
| --- | --- | --- |
| startSequence | Int32 | The starting sequence number of a message list |
| endSequence | Int32 | The ending sequence number of a message list |

### Return Value {#return-value-9}

Task object, with delegate for this operation

### See Also {#see-also-9}

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(string, string) {#deletemessagesasync_56}

Marks a message with the specified sequence number as deleted

```csharp
public Task DeleteMessagesAsync(string startUid, string endUid)
```

| Parameter | Type | Description |
| --- | --- | --- |
| startUid | String | The starting UID of a message list |
| endUid | String | The ending UID of a message list |

### Return Value {#return-value-10}

Task object, with delegate for this operation

### See Also {#see-also-10}

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(IConnection, int, int, long) {#deletemessagesasync_1}

Marks a message with the specified sequence number as deleted

```csharp
public Task DeleteMessagesAsync(IConnection connection, int startSequence, int endSequence, 
    long modificationSequence)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| startSequence | Int32 | The starting sequence number of a message list |
| endSequence | Int32 | The ending sequence number of a message list |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |

### Return Value {#return-value-11}

Task object, with delegate for this operation

### See Also {#see-also-11}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(IConnection, string, string, long) {#deletemessagesasync_27}

Marks a message with the specified unique identifier as deleted

```csharp
public Task DeleteMessagesAsync(IConnection connection, string startUid, string endUid, 
    long modificationSequence)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| startUid | String | The starting UID of a message list |
| endUid | String | The ending UID of a message list |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |

### Return Value {#return-value-12}

Task object, with delegate for this operation

### See Also {#see-also-12}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(int, int, long) {#deletemessagesasync_33}

Marks a message with the specified sequence number as deleted

```csharp
public Task DeleteMessagesAsync(int startSequence, int endSequence, long modificationSequence)
```

| Parameter | Type | Description |
| --- | --- | --- |
| startSequence | Int32 | The starting sequence number of a message list |
| endSequence | Int32 | The ending sequence number of a message list |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |

### Return Value {#return-value-13}

Task object, with delegate for this operation

### See Also {#see-also-13}

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(string, string, long) {#deletemessagesasync_59}

Marks a message with the specified unique identifier as deleted

```csharp
public Task DeleteMessagesAsync(string startUid, string endUid, long modificationSequence)
```

| Parameter | Type | Description |
| --- | --- | --- |
| startUid | String | The starting UID of a message list |
| endUid | String | The ending UID of a message list |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |

### Return Value {#return-value-14}

Task object, with delegate for this operation

### See Also {#see-also-14}

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(string, string, bool) {#deletemessagesasync_57}

Marks a message with the specified unique identifier as deleted and commits the deletions if user specifies this. This method works only if server supports UIDPLUS extension. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315)

```csharp
public Task DeleteMessagesAsync(string startUid, string endUid, bool commitNow)
```

| Parameter | Type | Description |
| --- | --- | --- |
| startUid | String | The starting UID of a message list |
| endUid | String | The ending UID of a message list |
| commitNow | Boolean | Defines whether message must be commited now. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315) |

### Return Value {#return-value-15}

Task object, with delegate for this operation

### See Also {#see-also-15}

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(IConnection, string, string, bool) {#deletemessagesasync_25}

Marks a message with the specified unique identifier as deleted and commits the deletions if user specifies this. This method works only if server supports UIDPLUS extension. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315)

```csharp
public Task DeleteMessagesAsync(IConnection connection, string startUid, string endUid, 
    bool commitNow)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| startUid | String | The starting UID of a message list |
| endUid | String | The ending UID of a message list |
| commitNow | Boolean | Defines whether message must be commited now. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315) |

### Return Value {#return-value-16}

Task object, with delegate for this operation

### See Also {#see-also-16}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(string, string, long, bool) {#deletemessagesasync_60}

Marks a message with the specified unique identifier as deleted and commits the deletions if user specifies this. This method works only if server supports UIDPLUS extension. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315)

```csharp
public Task DeleteMessagesAsync(string startUid, string endUid, long modificationSequence, 
    bool commitNow)
```

| Parameter | Type | Description |
| --- | --- | --- |
| startUid | String | The starting UID of a message list |
| endUid | String | The ending UID of a message list |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |
| commitNow | Boolean | Defines whether message must be commited now. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315) |

### Return Value {#return-value-17}

Task object, with delegate for this operation

### See Also {#see-also-17}

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(IConnection, string, string, long, bool) {#deletemessagesasync_28}

Marks a message with the specified unique identifier as deleted and commits the deletions if user specifies this. This method works only if server supports UIDPLUS extension. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315)

```csharp
public Task DeleteMessagesAsync(IConnection connection, string startUid, string endUid, 
    long modificationSequence, bool commitNow)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| startUid | String | The starting UID of a message list |
| endUid | String | The ending UID of a message list |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |
| commitNow | Boolean | Defines whether message must be commited now. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315) |

### Return Value {#return-value-18}

Task object, with delegate for this operation

### See Also {#see-also-18}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(IConnection, IEnumerable<ImapMessageInfo>) {#deletemessagesasync_4}

Marks a message with the specified sequence number as deleted

```csharp
public Task DeleteMessagesAsync(IConnection connection, IEnumerable<ImapMessageInfo> messageInfoSet)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| messageInfoSet | IEnumerable`1 | The set of ImapMessageInfo for deletion |

### Return Value {#return-value-19}

Task object, with delegate for this operation

### See Also {#see-also-19}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageInfo](../../imapmessageinfo/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(IEnumerable<ImapMessageInfo>) {#deletemessagesasync_36}

Marks a message with the specified sequence number as deleted

```csharp
public Task DeleteMessagesAsync(IEnumerable<ImapMessageInfo> messageInfoSet)
```

| Parameter | Type | Description |
| --- | --- | --- |
| messageInfoSet | IEnumerable`1 | The set of ImapMessageInfo for deletion |

### Return Value {#return-value-20}

Task object, with delegate for this operation

### See Also {#see-also-20}

* class [ImapMessageInfo](../../imapmessageinfo/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(IConnection, IEnumerable<ImapMessageInfo>, long) {#deletemessagesasync_7}

Marks a message with the specified unique identifier as deleted

```csharp
public Task DeleteMessagesAsync(IConnection connection, 
    IEnumerable<ImapMessageInfo> messageInfoSet, long modificationSequence)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| messageInfoSet | IEnumerable`1 | The set of ImapMessageInfo for deletion |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |

### Return Value {#return-value-21}

Task object, with delegate for this operation

### See Also {#see-also-21}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageInfo](../../imapmessageinfo/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(IEnumerable<ImapMessageInfo>, long) {#deletemessagesasync_39}

Marks a message with the specified unique identifier as deleted

```csharp
public Task DeleteMessagesAsync(IEnumerable<ImapMessageInfo> messageInfoSet, 
    long modificationSequence)
```

| Parameter | Type | Description |
| --- | --- | --- |
| messageInfoSet | IEnumerable`1 | The set of ImapMessageInfo for deletion |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |

### Return Value {#return-value-22}

Task object, with delegate for this operation

### See Also {#see-also-22}

* class [ImapMessageInfo](../../imapmessageinfo/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(IEnumerable<ImapMessageInfo>, bool) {#deletemessagesasync_37}

Marks a message with the specified unique identifier as deleted and commits the deletions if user specifies this. This method works only if server supports UIDPLUS extension. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315)

```csharp
public Task DeleteMessagesAsync(IEnumerable<ImapMessageInfo> messageInfoSet, bool commitNow)
```

| Parameter | Type | Description |
| --- | --- | --- |
| messageInfoSet | IEnumerable`1 | The set of ImapMessageInfo for deletion |
| commitNow | Boolean | Defines whether message must be commited now. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315) |

### Return Value {#return-value-23}

Task object, with delegate for this operation

### See Also {#see-also-23}

* class [ImapMessageInfo](../../imapmessageinfo/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(IConnection, IEnumerable<ImapMessageInfo>, bool) {#deletemessagesasync_5}

Marks a message with the specified unique identifier as deleted and commits the deletions if user specifies this. This method works only if server supports UIDPLUS extension. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315)

```csharp
public Task DeleteMessagesAsync(IConnection connection, 
    IEnumerable<ImapMessageInfo> messageInfoSet, bool commitNow)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| messageInfoSet | IEnumerable`1 | The set of ImapMessageInfo for deletion |
| commitNow | Boolean | Defines whether message must be commited now. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315) |

### Return Value {#return-value-24}

Task object, with delegate for this operation

### See Also {#see-also-24}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageInfo](../../imapmessageinfo/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(IEnumerable<ImapMessageInfo>, long, bool) {#deletemessagesasync_40}

Marks a message with the specified unique identifier as deleted and commits the deletions if user specifies this. This method works only if server supports UIDPLUS extension. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315)

```csharp
public Task DeleteMessagesAsync(IEnumerable<ImapMessageInfo> messageInfoSet, 
    long modificationSequence, bool commitNow)
```

| Parameter | Type | Description |
| --- | --- | --- |
| messageInfoSet | IEnumerable`1 | The set of ImapMessageInfo for deletion |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |
| commitNow | Boolean | Defines whether message must be commited now. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315) |

### Return Value {#return-value-25}

Task object, with delegate for this operation

### See Also {#see-also-25}

* class [ImapMessageInfo](../../imapmessageinfo/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(IConnection, IEnumerable<ImapMessageInfo>, long, bool) {#deletemessagesasync_8}

Marks a message with the specified unique identifier as deleted and commits the deletions if user specifies this. This method works only if server supports UIDPLUS extension. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315)

```csharp
public Task DeleteMessagesAsync(IConnection connection, 
    IEnumerable<ImapMessageInfo> messageInfoSet, long modificationSequence, bool commitNow)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| messageInfoSet | IEnumerable`1 | The set of ImapMessageInfo for deletion |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |
| commitNow | Boolean | Defines whether message must be commited now. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315) |

### Return Value {#return-value-26}

Task object, with delegate for this operation

### See Also {#see-also-26}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageInfo](../../imapmessageinfo/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(IConnection, IEnumerable<int>, CancellationToken) {#deletemessagesasync_15}

Marks a message with the specified sequence number as deleted

```csharp
public Task DeleteMessagesAsync(IConnection connection, IEnumerable<int> sequenceSet, 
    CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| sequenceSet | IEnumerable`1 | The set of sequence numbers for messages |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-27}

Task object, with delegate for this operation

### See Also {#see-also-27}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(IConnection, IEnumerable<string>, CancellationToken) {#deletemessagesasync_23}

Marks a message with the specified sequence number as deleted

```csharp
public Task DeleteMessagesAsync(IConnection connection, IEnumerable<string> uidSet, 
    CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| uidSet | IEnumerable`1 | The set of UID for messages |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-28}

Task object, with delegate for this operation

### See Also {#see-also-28}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(IEnumerable<int>, CancellationToken) {#deletemessagesasync_47}

Marks a message with the specified sequence number as deleted

```csharp
public Task DeleteMessagesAsync(IEnumerable<int> sequenceSet, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| sequenceSet | IEnumerable`1 | The set of sequence numbers for messages |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-29}

Task object, with delegate for this operation

### See Also {#see-also-29}

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(IEnumerable<string>, CancellationToken) {#deletemessagesasync_55}

Marks a message with the specified sequence number as deleted

```csharp
public Task DeleteMessagesAsync(IEnumerable<string> uidSet, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| uidSet | IEnumerable`1 | The set of UID for messages |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-30}

Task object, with delegate for this operation

### See Also {#see-also-30}

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(IConnection, IEnumerable<int>, long, CancellationToken) {#deletemessagesasync_14}

Marks a message with the specified sequence number as deleted

```csharp
public Task DeleteMessagesAsync(IConnection connection, IEnumerable<int> sequenceSet, 
    long modificationSequence, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| sequenceSet | IEnumerable`1 | The set of sequence numbers for messages |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-31}

Task object, with delegate for this operation

### See Also {#see-also-31}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(IConnection, IEnumerable<string>, long, CancellationToken) {#deletemessagesasync_22}

Marks a message with the specified unique identifier as deleted

```csharp
public Task DeleteMessagesAsync(IConnection connection, IEnumerable<string> uidSet, 
    long modificationSequence, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| uidSet | IEnumerable`1 | The set of UID for messages |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-32}

Task object, with delegate for this operation

### See Also {#see-also-32}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(IEnumerable<int>, long, CancellationToken) {#deletemessagesasync_46}

Marks a message with the specified sequence number as deleted

```csharp
public Task DeleteMessagesAsync(IEnumerable<int> sequenceSet, long modificationSequence, 
    CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| sequenceSet | IEnumerable`1 | The set of sequence numbers for messages |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-33}

Task object, with delegate for this operation

### See Also {#see-also-33}

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(IEnumerable<string>, long, CancellationToken) {#deletemessagesasync_54}

Marks a message with the specified unique identifier as deleted

```csharp
public Task DeleteMessagesAsync(IEnumerable<string> uidSet, long modificationSequence, 
    CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| uidSet | IEnumerable`1 | The set of UID for messages |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-34}

Task object, with delegate for this operation

### See Also {#see-also-34}

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(IEnumerable<string>, bool, CancellationToken) {#deletemessagesasync_50}

Marks a message with the specified unique identifier as deleted and commits the deletions if user specifies this. This method works only if server supports UIDPLUS extension. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315)

```csharp
public Task DeleteMessagesAsync(IEnumerable<string> uidSet, bool commitNow, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| uidSet | IEnumerable`1 | The set of UID for messages |
| commitNow | Boolean | Defines whether message must be commited now. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315) |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-35}

Task object, with delegate for this operation

### See Also {#see-also-35}

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(IConnection, IEnumerable<string>, bool, CancellationToken) {#deletemessagesasync_18}

Marks a message with the specified unique identifier as deleted and commits the deletions if user specifies this. This method works only if server supports UIDPLUS extension. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315)

```csharp
public Task DeleteMessagesAsync(IConnection connection, IEnumerable<string> uidSet, bool commitNow, 
    CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| uidSet | IEnumerable`1 | The set of UID for messages |
| commitNow | Boolean | Defines whether message must be commited now. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315) |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-36}

Task object, with delegate for this operation

### See Also {#see-also-36}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(IEnumerable<string>, long, bool, CancellationToken) {#deletemessagesasync_53}

Marks a message with the specified unique identifier as deleted and commits the deletions if user specifies this. This method works only if server supports UIDPLUS extension. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315)

```csharp
public Task DeleteMessagesAsync(IEnumerable<string> uidSet, long modificationSequence, 
    bool commitNow, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| uidSet | IEnumerable`1 | The set of UID for messages |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |
| commitNow | Boolean | Defines whether message must be commited now. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315) |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-37}

Task object, with delegate for this operation

### See Also {#see-also-37}

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(IConnection, IEnumerable<string>, long, bool, CancellationToken) {#deletemessagesasync_21}

Marks a message with the specified unique identifier as deleted and commits the deletions if user specifies this. This method works only if server supports UIDPLUS extension. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315)

```csharp
public Task DeleteMessagesAsync(IConnection connection, IEnumerable<string> uidSet, 
    long modificationSequence, bool commitNow, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| uidSet | IEnumerable`1 | The set of UID for messages |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |
| commitNow | Boolean | Defines whether message must be commited now. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315) |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-38}

Task object, with delegate for this operation

### See Also {#see-also-38}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(IConnection, int, int, CancellationToken) {#deletemessagesasync_3}

Marks a message with the specified sequence number as deleted

```csharp
public Task DeleteMessagesAsync(IConnection connection, int startSequence, int endSequence, 
    CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| startSequence | Int32 | The starting sequence number of a message list |
| endSequence | Int32 | The ending sequence number of a message list |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-39}

Task object, with delegate for this operation

### See Also {#see-also-39}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(IConnection, string, string, CancellationToken) {#deletemessagesasync_31}

Marks a message with the specified sequence number as deleted

```csharp
public Task DeleteMessagesAsync(IConnection connection, string startUid, string endUid, 
    CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| startUid | String | The starting UID of a message list |
| endUid | String | The ending UID of a message list |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-40}

Task object, with delegate for this operation

### See Also {#see-also-40}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(int, int, CancellationToken) {#deletemessagesasync_35}

Marks a message with the specified sequence number as deleted

```csharp
public Task DeleteMessagesAsync(int startSequence, int endSequence, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| startSequence | Int32 | The starting sequence number of a message list |
| endSequence | Int32 | The ending sequence number of a message list |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-41}

Task object, with delegate for this operation

### See Also {#see-also-41}

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(string, string, CancellationToken) {#deletemessagesasync_63}

Marks a message with the specified sequence number as deleted

```csharp
public Task DeleteMessagesAsync(string startUid, string endUid, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| startUid | String | The starting UID of a message list |
| endUid | String | The ending UID of a message list |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-42}

Task object, with delegate for this operation

### See Also {#see-also-42}

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(IConnection, int, int, long, CancellationToken) {#deletemessagesasync_2}

Marks a message with the specified sequence number as deleted

```csharp
public Task DeleteMessagesAsync(IConnection connection, int startSequence, int endSequence, 
    long modificationSequence, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| startSequence | Int32 | The starting sequence number of a message list |
| endSequence | Int32 | The ending sequence number of a message list |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-43}

Task object, with delegate for this operation

### See Also {#see-also-43}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(IConnection, string, string, long, CancellationToken) {#deletemessagesasync_30}

Marks a message with the specified unique identifier as deleted

```csharp
public Task DeleteMessagesAsync(IConnection connection, string startUid, string endUid, 
    long modificationSequence, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| startUid | String | The starting UID of a message list |
| endUid | String | The ending UID of a message list |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-44}

Task object, with delegate for this operation

### See Also {#see-also-44}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(int, int, long, CancellationToken) {#deletemessagesasync_34}

Marks a message with the specified sequence number as deleted

```csharp
public Task DeleteMessagesAsync(int startSequence, int endSequence, long modificationSequence, 
    CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| startSequence | Int32 | The starting sequence number of a message list |
| endSequence | Int32 | The ending sequence number of a message list |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-45}

Task object, with delegate for this operation

### See Also {#see-also-45}

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(string, string, long, CancellationToken) {#deletemessagesasync_62}

Marks a message with the specified unique identifier as deleted

```csharp
public Task DeleteMessagesAsync(string startUid, string endUid, long modificationSequence, 
    CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| startUid | String | The starting UID of a message list |
| endUid | String | The ending UID of a message list |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-46}

Task object, with delegate for this operation

### See Also {#see-also-46}

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(string, string, bool, CancellationToken) {#deletemessagesasync_58}

Marks a message with the specified unique identifier as deleted and commits the deletions if user specifies this. This method works only if server supports UIDPLUS extension. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315)

```csharp
public Task DeleteMessagesAsync(string startUid, string endUid, bool commitNow, 
    CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| startUid | String | The starting UID of a message list |
| endUid | String | The ending UID of a message list |
| commitNow | Boolean | Defines whether message must be commited now. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315) |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-47}

Task object, with delegate for this operation

### See Also {#see-also-47}

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(IConnection, string, string, bool, CancellationToken) {#deletemessagesasync_26}

Marks a message with the specified unique identifier as deleted and commits the deletions if user specifies this. This method works only if server supports UIDPLUS extension. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315)

```csharp
public Task DeleteMessagesAsync(IConnection connection, string startUid, string endUid, 
    bool commitNow, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| startUid | String | The starting UID of a message list |
| endUid | String | The ending UID of a message list |
| commitNow | Boolean | Defines whether message must be commited now. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315) |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-48}

Task object, with delegate for this operation

### See Also {#see-also-48}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(string, string, long, bool, CancellationToken) {#deletemessagesasync_61}

Marks a message with the specified unique identifier as deleted and commits the deletions if user specifies this. This method works only if server supports UIDPLUS extension. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315)

```csharp
public Task DeleteMessagesAsync(string startUid, string endUid, long modificationSequence, 
    bool commitNow, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| startUid | String | The starting UID of a message list |
| endUid | String | The ending UID of a message list |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |
| commitNow | Boolean | Defines whether message must be commited now. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315) |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-49}

Task object, with delegate for this operation

### See Also {#see-also-49}

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(IConnection, string, string, long, bool, CancellationToken) {#deletemessagesasync_29}

Marks a message with the specified unique identifier as deleted and commits the deletions if user specifies this. This method works only if server supports UIDPLUS extension. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315)

```csharp
public Task DeleteMessagesAsync(IConnection connection, string startUid, string endUid, 
    long modificationSequence, bool commitNow, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| startUid | String | The starting UID of a message list |
| endUid | String | The ending UID of a message list |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |
| commitNow | Boolean | Defines whether message must be commited now. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315) |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-50}

Task object, with delegate for this operation

### See Also {#see-also-50}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(IConnection, IEnumerable<ImapMessageInfo>, CancellationToken) {#deletemessagesasync_11}

Marks a message with the specified sequence number as deleted

```csharp
public Task DeleteMessagesAsync(IConnection connection, 
    IEnumerable<ImapMessageInfo> messageInfoSet, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| messageInfoSet | IEnumerable`1 | The set of ImapMessageInfo for deletion |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-51}

Task object, with delegate for this operation

### See Also {#see-also-51}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageInfo](../../imapmessageinfo/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(IEnumerable<ImapMessageInfo>, CancellationToken) {#deletemessagesasync_43}

Marks a message with the specified sequence number as deleted

```csharp
public Task DeleteMessagesAsync(IEnumerable<ImapMessageInfo> messageInfoSet, 
    CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| messageInfoSet | IEnumerable`1 | The set of ImapMessageInfo for deletion |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-52}

Task object, with delegate for this operation

### See Also {#see-also-52}

* class [ImapMessageInfo](../../imapmessageinfo/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(IConnection, IEnumerable<ImapMessageInfo>, long, CancellationToken) {#deletemessagesasync_10}

Marks a message with the specified unique identifier as deleted

```csharp
public Task DeleteMessagesAsync(IConnection connection, 
    IEnumerable<ImapMessageInfo> messageInfoSet, long modificationSequence, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| messageInfoSet | IEnumerable`1 | The set of ImapMessageInfo for deletion |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-53}

Task object, with delegate for this operation

### See Also {#see-also-53}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageInfo](../../imapmessageinfo/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(IEnumerable<ImapMessageInfo>, long, CancellationToken) {#deletemessagesasync_42}

Marks a message with the specified unique identifier as deleted

```csharp
public Task DeleteMessagesAsync(IEnumerable<ImapMessageInfo> messageInfoSet, 
    long modificationSequence, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| messageInfoSet | IEnumerable`1 | The set of ImapMessageInfo for deletion |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-54}

Task object, with delegate for this operation

### See Also {#see-also-54}

* class [ImapMessageInfo](../../imapmessageinfo/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(IEnumerable<ImapMessageInfo>, bool, CancellationToken) {#deletemessagesasync_38}

Marks a message with the specified unique identifier as deleted and commits the deletions if user specifies this. This method works only if server supports UIDPLUS extension. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315)

```csharp
public Task DeleteMessagesAsync(IEnumerable<ImapMessageInfo> messageInfoSet, bool commitNow, 
    CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| messageInfoSet | IEnumerable`1 | The set of ImapMessageInfo for deletion |
| commitNow | Boolean | Defines whether message must be commited now. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315) |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-55}

Task object, with delegate for this operation

### See Also {#see-also-55}

* class [ImapMessageInfo](../../imapmessageinfo/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(IConnection, IEnumerable<ImapMessageInfo>, bool, CancellationToken) {#deletemessagesasync_6}

Marks a message with the specified unique identifier as deleted and commits the deletions if user specifies this. This method works only if server supports UIDPLUS extension. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315)

```csharp
public Task DeleteMessagesAsync(IConnection connection, 
    IEnumerable<ImapMessageInfo> messageInfoSet, bool commitNow, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| messageInfoSet | IEnumerable`1 | The set of ImapMessageInfo for deletion |
| commitNow | Boolean | Defines whether message must be commited now. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315) |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-56}

Task object, with delegate for this operation

### See Also {#see-also-56}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageInfo](../../imapmessageinfo/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(IEnumerable<ImapMessageInfo>, long, bool, CancellationToken) {#deletemessagesasync_41}

Marks a message with the specified unique identifier as deleted and commits the deletions if user specifies this. This method works only if server supports UIDPLUS extension. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315)

```csharp
public Task DeleteMessagesAsync(IEnumerable<ImapMessageInfo> messageInfoSet, 
    long modificationSequence, bool commitNow, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| messageInfoSet | IEnumerable`1 | The set of ImapMessageInfo for deletion |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |
| commitNow | Boolean | Defines whether message must be commited now. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315) |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-57}

Task object, with delegate for this operation

### See Also {#see-also-57}

* class [ImapMessageInfo](../../imapmessageinfo/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(IConnection, IEnumerable<ImapMessageInfo>, long, bool, CancellationToken) {#deletemessagesasync_9}

Marks a message with the specified unique identifier as deleted and commits the deletions if user specifies this. This method works only if server supports UIDPLUS extension. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315)

```csharp
public Task DeleteMessagesAsync(IConnection connection, 
    IEnumerable<ImapMessageInfo> messageInfoSet, long modificationSequence, bool commitNow, 
    CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| messageInfoSet | IEnumerable`1 | The set of ImapMessageInfo for deletion |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |
| commitNow | Boolean | Defines whether message must be commited now. Please, read more [https://tools.ietf.org/html/rfc4315](https://tools.ietf.org/html/rfc4315) |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-58}

Task object, with delegate for this operation

### See Also {#see-also-58}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageInfo](../../imapmessageinfo/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(IConnection, IEnumerable<int>) {#deletemessagesasync_12}

Marks a message with the specified sequence number as deleted

```csharp
public Task DeleteMessagesAsync(IConnection connection, IEnumerable<int> sequenceSet)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| sequenceSet | IEnumerable`1 | The set of sequence numbers for messages |

### Return Value {#return-value-59}

Task object, with delegate for this operation

### See Also {#see-also-59}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(IConnection, IEnumerable<string>) {#deletemessagesasync_16}

Marks a message with the specified sequence number as deleted

```csharp
public Task DeleteMessagesAsync(IConnection connection, IEnumerable<string> uidSet)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| uidSet | IEnumerable`1 | The set of UID for messages |

### Return Value {#return-value-60}

Task object, with delegate for this operation

### See Also {#see-also-60}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(IEnumerable<int>) {#deletemessagesasync_44}

Marks a message with the specified sequence number as deleted

```csharp
public Task DeleteMessagesAsync(IEnumerable<int> sequenceSet)
```

| Parameter | Type | Description |
| --- | --- | --- |
| sequenceSet | IEnumerable`1 | The set of sequence numbers for messages |

### Return Value {#return-value-61}

Task object, with delegate for this operation

### See Also {#see-also-61}

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(IEnumerable<string>) {#deletemessagesasync_48}

Marks a message with the specified sequence number as deleted

```csharp
public Task DeleteMessagesAsync(IEnumerable<string> uidSet)
```

| Parameter | Type | Description |
| --- | --- | --- |
| uidSet | IEnumerable`1 | The set of UID for messages |

### Return Value {#return-value-62}

Task object, with delegate for this operation

### See Also {#see-also-62}

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(IConnection, IEnumerable<int>, long) {#deletemessagesasync_13}

Marks a message with the specified sequence number as deleted

```csharp
public Task DeleteMessagesAsync(IConnection connection, IEnumerable<int> sequenceSet, 
    long modificationSequence)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| sequenceSet | IEnumerable`1 | The set of sequence numbers for messages |
| modificationSequence | Int64 | Modification sequence. Please, read more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162) |

### Return Value {#return-value-63}

Task object, with delegate for this operation

### See Also {#see-also-63}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)
