---
title: "ImapClient.ListMessagesAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "ImapClient method. Gets the list of messages in the specified folder"
type: docs
url: "/net/aspose.email.clients.imap/imapclient/listmessagesasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.imap/imapclient/listmessagesasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:13:57+00:00"
---
## ListMessagesAsync(IConnection, string, long, bool, IEnumerable<string>) {#listmessagesasync_17}

Gets the list of messages in the specified folder

```csharp
public Task<ImapMessageInfoCollection> ListMessagesAsync(IConnection connection, string folderName, 
    long modificationSequence, bool retrieveRecursively, IEnumerable<string> messageExtraFields)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| folderName | String | Folder to retrieve messages. |
| modificationSequence | Int64 | Modification sequence |
| retrieveRecursively | Boolean | Indicates, if messages have to be retrieved recursively. |
| messageExtraFields | IEnumerable`1 | List of extra parameters for a message wich will be requested. |

### Return Value {#return-value}

Task object, with delegate for this operation

### See Also {#see-also}

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(IConnection) {#listmessagesasync_1}

Gets the list of messages in the current folder

```csharp
public Task<ImapMessageInfoCollection> ListMessagesAsync(IConnection connection)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |

### Return Value {#return-value-1}

Task object, with delegate for this operation

### See Also {#see-also-1}

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(IConnection, string) {#listmessagesasync_12}

Gets the list of messages in the specified folder

```csharp
public Task<ImapMessageInfoCollection> ListMessagesAsync(IConnection connection, string folderName)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| folderName | String | Folder to retrieve messages. |

### Return Value {#return-value-2}

Task object, with delegate for this operation

### See Also {#see-also-2}

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(IConnection, bool) {#listmessagesasync_6}

Gets the list of messages in the current folder

```csharp
public Task<ImapMessageInfoCollection> ListMessagesAsync(IConnection connection, 
    bool retrieveRecursively)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| retrieveRecursively | Boolean | Indicates, if messages have to be retrieved recursively. |

### Return Value {#return-value-3}

Task object, with delegate for this operation

### See Also {#see-also-3}

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(IConnection, long) {#listmessagesasync_10}

Gets the list of messages in the current folder that have a modification sequence bigger than specified value. Please, see more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162)

```csharp
public Task<ImapMessageInfoCollection> ListMessagesAsync(IConnection connection, 
    long modificationSequence)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| modificationSequence | Int64 | Modification sequence |

### Return Value {#return-value-4}

Task object, with delegate for this operation

### See Also {#see-also-4}

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(IConnection, string, bool) {#listmessagesasync_15}

Gets the list of messages in the specified folder

```csharp
public Task<ImapMessageInfoCollection> ListMessagesAsync(IConnection connection, string folderName, 
    bool retrieveRecursively)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| folderName | String | Folder to retrieve messages. |
| retrieveRecursively | Boolean | Indicates, if messages have to be retrieved recursively. |

### Return Value {#return-value-5}

Task object, with delegate for this operation

### See Also {#see-also-5}

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync() {#listmessagesasync}

Gets the list of messages in the current folder

```csharp
public Task<ImapMessageInfoCollection> ListMessagesAsync()
```

### Return Value {#return-value-6}

Task object, with delegate for this operation

### See Also {#see-also-6}

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(IEnumerable<string>) {#listmessagesasync_31}

Gets the list of messages in the current folder

```csharp
public Task<ImapMessageInfoCollection> ListMessagesAsync(IEnumerable<string> messageExtraFields)
```

| Parameter | Type | Description |
| --- | --- | --- |
| messageExtraFields | IEnumerable`1 | List of extra parameters for a message wich will be requested. |

### Return Value {#return-value-7}

Task object, with delegate for this operation

### See Also {#see-also-7}

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(bool) {#listmessagesasync_25}

Gets the list of messages in the current folder

```csharp
public Task<ImapMessageInfoCollection> ListMessagesAsync(bool retrieveRecursively)
```

| Parameter | Type | Description |
| --- | --- | --- |
| retrieveRecursively | Boolean | Indicates, if messages have to be retrieved recursively. |

### Return Value {#return-value-8}

Task object, with delegate for this operation

### See Also {#see-also-8}

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(string) {#listmessagesasync_33}

Gets the list of messages in the specified folder

```csharp
public Task<ImapMessageInfoCollection> ListMessagesAsync(string folderName)
```

| Parameter | Type | Description |
| --- | --- | --- |
| folderName | String | Folder to retrieve messages. |

### Return Value {#return-value-9}

Task object, with delegate for this operation

### See Also {#see-also-9}

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(string, bool) {#listmessagesasync_36}

Gets the list of messages in the specified folder

```csharp
public Task<ImapMessageInfoCollection> ListMessagesAsync(string folderName, 
    bool retrieveRecursively)
```

| Parameter | Type | Description |
| --- | --- | --- |
| folderName | String | Folder to retrieve messages. |
| retrieveRecursively | Boolean | Indicates, if messages have to be retrieved recursively. |

### Return Value {#return-value-10}

Task object, with delegate for this operation

### See Also {#see-also-10}

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(string, bool, IEnumerable<string>) {#listmessagesasync_37}

Gets the list of messages in the specified folder

```csharp
public Task<ImapMessageInfoCollection> ListMessagesAsync(string folderName, 
    bool retrieveRecursively, IEnumerable<string> messageExtraFields)
```

| Parameter | Type | Description |
| --- | --- | --- |
| folderName | String | Folder to retrieve messages. |
| retrieveRecursively | Boolean | Indicates, if messages have to be retrieved recursively. |
| messageExtraFields | IEnumerable`1 | List of extra parameters for a message wich will be requested. |

### Return Value {#return-value-11}

Task object, with delegate for this operation

### See Also {#see-also-11}

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(long) {#listmessagesasync_29}

Gets the list of messages in the current folder that have a modification sequence bigger than specified value. Please, see more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162)

```csharp
public Task<ImapMessageInfoCollection> ListMessagesAsync(long modificationSequence)
```

| Parameter | Type | Description |
| --- | --- | --- |
| modificationSequence | Int64 | Modification sequence |

### Return Value {#return-value-12}

Task object, with delegate for this operation

### See Also {#see-also-12}

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(IConnection, string, MailQuery, int) {#listmessagesasync_13}

Gets the list of messages in the current folder.

```csharp
public Task<ImapMessageInfoCollection> ListMessagesAsync(IConnection connection, string folderName, 
    MailQuery query, int maxNumberOfMessages)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| folderName | String | Messages location |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) that represents search query. |
| maxNumberOfMessages | Int32 | Maximum number of messages. |

### Return Value {#return-value-13}

Collection of ImapMessageInfo objects.

### See Also {#see-also-13}

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(IConnection, MailQuery) {#listmessagesasync_2}

Gets the list of messages in the current folder.

```csharp
public Task<ImapMessageInfoCollection> ListMessagesAsync(IConnection connection, MailQuery query)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) that represents search query. |

### Return Value {#return-value-14}

Collection of ImapMessageInfo objects.

### See Also {#see-also-14}

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(IConnection, MailQuery, int) {#listmessagesasync_3}

Gets the list of messages in the current folder.

```csharp
public Task<ImapMessageInfoCollection> ListMessagesAsync(IConnection connection, MailQuery query, 
    int maxNumberOfMessages)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) that represents search query. |
| maxNumberOfMessages | Int32 | Maximum number of messages. |

### Return Value {#return-value-15}

Collection of ImapMessageInfo objects.

### See Also {#see-also-15}

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(MailQuery) {#listmessagesasync_21}

Gets the list of messages in the current folder.

```csharp
public Task<ImapMessageInfoCollection> ListMessagesAsync(MailQuery query)
```

| Parameter | Type | Description |
| --- | --- | --- |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) that represents search query. |

### Return Value {#return-value-16}

Collection of ImapMessageInfo objects.

### See Also {#see-also-16}

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(string, MailQuery, int) {#listmessagesasync_34}

Gets the list of messages in the current folder.

```csharp
public Task<ImapMessageInfoCollection> ListMessagesAsync(string folderName, MailQuery query, 
    int maxNumberOfMessages)
```

| Parameter | Type | Description |
| --- | --- | --- |
| folderName | String | Messages location |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) that represents search query. |
| maxNumberOfMessages | Int32 | Maximum number of messages. |

### Return Value {#return-value-17}

Collection of ImapMessageInfo objects.

### See Also {#see-also-17}

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(MailQuery, int) {#listmessagesasync_22}

Gets the list of messages in the current folder.

```csharp
public Task<ImapMessageInfoCollection> ListMessagesAsync(MailQuery query, int maxNumberOfMessages)
```

| Parameter | Type | Description |
| --- | --- | --- |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) that represents search query. |
| maxNumberOfMessages | Int32 | Maximum number of messages. |

### Return Value {#return-value-18}

Collection of ImapMessageInfo objects.

### See Also {#see-also-18}

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(IConnection, int) {#listmessagesasync_8}

Gets the list of messages in the current folder.

```csharp
public Task<ImapMessageInfoCollection> ListMessagesAsync(IConnection connection, 
    int maxNumberOfMessages)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| maxNumberOfMessages | Int32 | Maximum number of messages. |

### Return Value {#return-value-19}

Task object, with delegate for this operation

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| ArgumentOutOfRangeException | *maxNumberOfMessages* is negative. |

### See Also {#see-also-19}

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(int) {#listmessagesasync_27}

Gets the list of messages in the current folder.

```csharp
public Task<ImapMessageInfoCollection> ListMessagesAsync(int maxNumberOfMessages)
```

| Parameter | Type | Description |
| --- | --- | --- |
| maxNumberOfMessages | Int32 | Maximum number of messages. |

### Return Value {#return-value-20}

Task object, with delegate for this operation

### Exceptions {#exceptions-1}

| exception | condition |
| --- | --- |
| ArgumentOutOfRangeException | *maxNumberOfMessages* is negative. |

### See Also {#see-also-20}

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(IConnection, string, long, bool, IEnumerable<string>, CancellationToken) {#listmessagesasync_18}

Gets the list of messages in the specified folder

```csharp
public Task<ImapMessageInfoCollection> ListMessagesAsync(IConnection connection, string folderName, 
    long modificationSequence, bool retrieveRecursively, IEnumerable<string> messageExtraFields, 
    CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| folderName | String | Folder to retrieve messages. |
| modificationSequence | Int64 | Modification sequence |
| retrieveRecursively | Boolean | Indicates, if messages have to be retrieved recursively. |
| messageExtraFields | IEnumerable`1 | List of extra parameters for a message wich will be requested. |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-21}

Task object, with delegate for this operation

### See Also {#see-also-21}

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(IConnection, CancellationToken) {#listmessagesasync_20}

Gets the list of messages in the current folder

```csharp
public Task<ImapMessageInfoCollection> ListMessagesAsync(IConnection connection, 
    CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-22}

Task object, with delegate for this operation

### See Also {#see-also-22}

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(IConnection, string, CancellationToken) {#listmessagesasync_19}

Gets the list of messages in the specified folder

```csharp
public Task<ImapMessageInfoCollection> ListMessagesAsync(IConnection connection, string folderName, 
    CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| folderName | String | Folder to retrieve messages. |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-23}

Task object, with delegate for this operation

### See Also {#see-also-23}

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(IConnection, bool, CancellationToken) {#listmessagesasync_7}

Gets the list of messages in the current folder

```csharp
public Task<ImapMessageInfoCollection> ListMessagesAsync(IConnection connection, 
    bool retrieveRecursively, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| retrieveRecursively | Boolean | Indicates, if messages have to be retrieved recursively. |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-24}

Task object, with delegate for this operation

### See Also {#see-also-24}

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(IConnection, long, CancellationToken) {#listmessagesasync_11}

Gets the list of messages in the current folder that have a modification sequence bigger than specified value. Please, see more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162)

```csharp
public Task<ImapMessageInfoCollection> ListMessagesAsync(IConnection connection, 
    long modificationSequence, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| modificationSequence | Int64 | Modification sequence |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-25}

Task object, with delegate for this operation

### See Also {#see-also-25}

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(IConnection, string, bool, CancellationToken) {#listmessagesasync_16}

Gets the list of messages in the specified folder

```csharp
public Task<ImapMessageInfoCollection> ListMessagesAsync(IConnection connection, string folderName, 
    bool retrieveRecursively, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| folderName | String | Folder to retrieve messages. |
| retrieveRecursively | Boolean | Indicates, if messages have to be retrieved recursively. |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-26}

Task object, with delegate for this operation

### See Also {#see-also-26}

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(CancellationToken) {#listmessagesasync_41}

Gets the list of messages in the current folder

```csharp
public Task<ImapMessageInfoCollection> ListMessagesAsync(CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-27}

Task object, with delegate for this operation

### See Also {#see-also-27}

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(IEnumerable<string>, CancellationToken) {#listmessagesasync_32}

Gets the list of messages in the current folder

```csharp
public Task<ImapMessageInfoCollection> ListMessagesAsync(IEnumerable<string> messageExtraFields, 
    CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| messageExtraFields | IEnumerable`1 | List of extra parameters for a message wich will be requested. |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-28}

Task object, with delegate for this operation

### See Also {#see-also-28}

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(bool, CancellationToken) {#listmessagesasync_26}

Gets the list of messages in the current folder

```csharp
public Task<ImapMessageInfoCollection> ListMessagesAsync(bool retrieveRecursively, 
    CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| retrieveRecursively | Boolean | Indicates, if messages have to be retrieved recursively. |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-29}

Task object, with delegate for this operation

### See Also {#see-also-29}

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(string, CancellationToken) {#listmessagesasync_40}

Gets the list of messages in the specified folder

```csharp
public Task<ImapMessageInfoCollection> ListMessagesAsync(string folderName, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| folderName | String | Folder to retrieve messages. |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-30}

Task object, with delegate for this operation

### See Also {#see-also-30}

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(string, bool, CancellationToken) {#listmessagesasync_39}

Gets the list of messages in the specified folder

```csharp
public Task<ImapMessageInfoCollection> ListMessagesAsync(string folderName, 
    bool retrieveRecursively, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| folderName | String | Folder to retrieve messages. |
| retrieveRecursively | Boolean | Indicates, if messages have to be retrieved recursively. |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-31}

Task object, with delegate for this operation

### See Also {#see-also-31}

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(string, bool, IEnumerable<string>, CancellationToken) {#listmessagesasync_38}

Gets the list of messages in the specified folder

```csharp
public Task<ImapMessageInfoCollection> ListMessagesAsync(string folderName, 
    bool retrieveRecursively, IEnumerable<string> messageExtraFields, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| folderName | String | Folder to retrieve messages. |
| retrieveRecursively | Boolean | Indicates, if messages have to be retrieved recursively. |
| messageExtraFields | IEnumerable`1 | List of extra parameters for a message wich will be requested. |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-32}

Task object, with delegate for this operation

### See Also {#see-also-32}

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(long, CancellationToken) {#listmessagesasync_30}

Gets the list of messages in the current folder that have a modification sequence bigger than specified value. Please, see more [https://tools.ietf.org/html/rfc7162](https://tools.ietf.org/html/rfc7162)

```csharp
public Task<ImapMessageInfoCollection> ListMessagesAsync(long modificationSequence, 
    CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| modificationSequence | Int64 | Modification sequence |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-33}

Task object, with delegate for this operation

### See Also {#see-also-33}

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(IConnection, string, MailQuery, int, CancellationToken) {#listmessagesasync_14}

Gets the list of messages in the current folder.

```csharp
public Task<ImapMessageInfoCollection> ListMessagesAsync(IConnection connection, string folderName, 
    MailQuery query, int maxNumberOfMessages, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| folderName | String | Messages location |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) that represents search query. |
| maxNumberOfMessages | Int32 | Maximum number of messages. |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-34}

Collection of ImapMessageInfo objects.

### See Also {#see-also-34}

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(IConnection, MailQuery, CancellationToken) {#listmessagesasync_5}

Gets the list of messages in the current folder.

```csharp
public Task<ImapMessageInfoCollection> ListMessagesAsync(IConnection connection, MailQuery query, 
    CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) that represents search query. |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-35}

Collection of ImapMessageInfo objects.

### See Also {#see-also-35}

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(IConnection, MailQuery, int, CancellationToken) {#listmessagesasync_4}

Gets the list of messages in the current folder.

```csharp
public Task<ImapMessageInfoCollection> ListMessagesAsync(IConnection connection, MailQuery query, 
    int maxNumberOfMessages, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) that represents search query. |
| maxNumberOfMessages | Int32 | Maximum number of messages. |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-36}

Collection of ImapMessageInfo objects.

### See Also {#see-also-36}

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(MailQuery, CancellationToken) {#listmessagesasync_24}

Gets the list of messages in the current folder.

```csharp
public Task<ImapMessageInfoCollection> ListMessagesAsync(MailQuery query, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) that represents search query. |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-37}

Collection of ImapMessageInfo objects.

### See Also {#see-also-37}

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(string, MailQuery, int, CancellationToken) {#listmessagesasync_35}

Gets the list of messages in the current folder.

```csharp
public Task<ImapMessageInfoCollection> ListMessagesAsync(string folderName, MailQuery query, 
    int maxNumberOfMessages, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| folderName | String | Messages location |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) that represents search query. |
| maxNumberOfMessages | Int32 | Maximum number of messages. |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-38}

Collection of ImapMessageInfo objects.

### See Also {#see-also-38}

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(MailQuery, int, CancellationToken) {#listmessagesasync_23}

Gets the list of messages in the current folder.

```csharp
public Task<ImapMessageInfoCollection> ListMessagesAsync(MailQuery query, int maxNumberOfMessages, 
    CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) that represents search query. |
| maxNumberOfMessages | Int32 | Maximum number of messages. |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-39}

Collection of ImapMessageInfo objects.

### See Also {#see-also-39}

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(IConnection, int, CancellationToken) {#listmessagesasync_9}

Gets the list of messages in the current folder.

```csharp
public Task<ImapMessageInfoCollection> ListMessagesAsync(IConnection connection, 
    int maxNumberOfMessages, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| maxNumberOfMessages | Int32 | Maximum number of messages. |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-40}

Task object, with delegate for this operation

### Exceptions {#exceptions-2}

| exception | condition |
| --- | --- |
| ArgumentOutOfRangeException | *maxNumberOfMessages* is negative. |

### See Also {#see-also-40}

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(int, CancellationToken) {#listmessagesasync_28}

Gets the list of messages in the current folder.

```csharp
public Task<ImapMessageInfoCollection> ListMessagesAsync(int maxNumberOfMessages, 
    CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| maxNumberOfMessages | Int32 | Maximum number of messages. |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-41}

Task object, with delegate for this operation

### Exceptions {#exceptions-3}

| exception | condition |
| --- | --- |
| ArgumentOutOfRangeException | *maxNumberOfMessages* is negative. |

### See Also {#see-also-41}

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)
