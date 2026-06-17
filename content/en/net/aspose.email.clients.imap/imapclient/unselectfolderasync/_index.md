---
title: "ImapClient.UnselectFolderAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "ImapClient method. Permanently removes all messages marked as deleted for currently selected folder and removes selectedstate for this folder"
type: docs
url: "/net/aspose.email.clients.imap/imapclient/unselectfolderasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.imap/imapclient/unselectfolderasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:14:42+00:00"
---
## UnselectFolderAsync(IConnection) {#unselectfolderasync_1}

Permanently removes all messages marked as deleted for currently selected folder and removes selected-state for this folder.

```csharp
public Task UnselectFolderAsync(IConnection connection)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |

### Return Value {#return-value}

Task object, with delegate for this operation

### See Also {#see-also}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## UnselectFolderAsync() {#unselectfolderasync}

Permanently removes all messages marked as deleted for currently selected folder and removes selected-state for this folder.

```csharp
public Task UnselectFolderAsync()
```

### Return Value {#return-value-1}

Task object, with delegate for this operation

### See Also {#see-also-1}

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## UnselectFolderAsync(IConnection, bool) {#unselectfolderasync_2}

Unselects folder which are currently selected. if doNotExpunge property is true, all messages are marked as deleted are removed, otherwise deletion canceled. Please note, this operation works only in case if server supports RFC3691 See more [https://tools.ietf.org/html/rfc3691](https://tools.ietf.org/html/rfc3691)

```csharp
public Task UnselectFolderAsync(IConnection connection, bool doNotExpunge)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| doNotExpunge | Boolean | Specifies whether messages marked as deleted should be removed. |

### Return Value {#return-value-2}

Task object, with delegate for this operation

### See Also {#see-also-2}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## UnselectFolderAsync(bool) {#unselectfolderasync_5}

Unselects folder which are currently selected. if doNotExpunge property is true, all messages are marked as deleted are removed, otherwise deletion canceled. Please note, this operation works only in case if server supports RFC3691 See more [https://tools.ietf.org/html/rfc3691](https://tools.ietf.org/html/rfc3691)

```csharp
public Task UnselectFolderAsync(bool doNotExpunge)
```

| Parameter | Type | Description |
| --- | --- | --- |
| doNotExpunge | Boolean | Specifies whether messages marked as deleted should be removed. |

### Return Value {#return-value-3}

Task object, with delegate for this operation

### See Also {#see-also-3}

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## UnselectFolderAsync(IConnection, CancellationToken) {#unselectfolderasync_4}

Permanently removes all messages marked as deleted for currently selected folder and removes selected-state for this folder.

```csharp
public Task UnselectFolderAsync(IConnection connection, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-4}

Task object, with delegate for this operation

### See Also {#see-also-4}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## UnselectFolderAsync(CancellationToken) {#unselectfolderasync_7}

Permanently removes all messages marked as deleted for currently selected folder and removes selected-state for this folder.

```csharp
public Task UnselectFolderAsync(CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-5}

Task object, with delegate for this operation

### See Also {#see-also-5}

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## UnselectFolderAsync(IConnection, bool, CancellationToken) {#unselectfolderasync_3}

Unselects folder which are currently selected. if doNotExpunge property is true, all messages are marked as deleted are removed, otherwise deletion canceled. Please note, this operation works only in case if server supports RFC3691 See more [https://tools.ietf.org/html/rfc3691](https://tools.ietf.org/html/rfc3691)

```csharp
public Task UnselectFolderAsync(IConnection connection, bool doNotExpunge, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| doNotExpunge | Boolean | Specifies whether messages marked as deleted should be removed. |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-6}

Task object, with delegate for this operation

### See Also {#see-also-6}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## UnselectFolderAsync(bool, CancellationToken) {#unselectfolderasync_6}

Unselects folder which are currently selected. if doNotExpunge property is true, all messages are marked as deleted are removed, otherwise deletion canceled. Please note, this operation works only in case if server supports RFC3691 See more [https://tools.ietf.org/html/rfc3691](https://tools.ietf.org/html/rfc3691)

```csharp
public Task UnselectFolderAsync(bool doNotExpunge, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| doNotExpunge | Boolean | Specifies whether messages marked as deleted should be removed. |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-7}

Task object, with delegate for this operation

### See Also {#see-also-7}

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)
