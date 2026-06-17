---
title: "ImapClient.AppendMessageAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "ImapClient method. Uploads the mail message to the current folder If current folder hasnt been specified default folder is used"
type: docs
url: "/net/aspose.email.clients.imap/imapclient/appendmessageasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.imap/imapclient/appendmessageasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:12:54+00:00"
---
## AppendMessageAsync(IConnection, MailMessage) {#appendmessageasync}

Uploads the mail message to the current folder If current folder hasn’t been specified default folder is used.

```csharp
public Task<string> AppendMessageAsync(IConnection connection, MailMessage message)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| message | MailMessage | Mail message to be upload |

### Return Value {#return-value}

Task object, with delegate for this operation

### See Also {#see-also}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessageAsync(IConnection, string, MailMessage) {#appendmessageasync_3}

Uploads the mail message to the specified folder

```csharp
public Task<string> AppendMessageAsync(IConnection connection, string folderName, 
    MailMessage message)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| folderName | String | Folder that will receive the mail message |
| message | MailMessage | Mail message to be upload |

### Return Value {#return-value-1}

Task object, with delegate for this operation

### See Also {#see-also-1}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessageAsync(IConnection, string) {#appendmessageasync_2}

Uploads the mail message to the current folder If current folder hasn’t been specified default folder is used.

```csharp
public Task<string> AppendMessageAsync(IConnection connection, string fileName)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| fileName | String | File name (*.eml) of the mail message that will be uploaded |

### Return Value {#return-value-2}

Task object, with delegate for this operation

### See Also {#see-also-2}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessageAsync(IConnection, string, string) {#appendmessageasync_5}

Uploads the mail message to the specified folder

```csharp
public Task<string> AppendMessageAsync(IConnection connection, string folderName, string fileName)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| folderName | String | Folder that will receive the mail message |
| fileName | String | File name (*.eml) of the mail message that will be uploaded |

### Return Value {#return-value-3}

Task object, with delegate for this operation

### See Also {#see-also-3}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessageAsync(MailMessage) {#appendmessageasync_8}

Uploads the mail message to the current folder If current folder hasn’t been specified default folder is used.

```csharp
public Task<string> AppendMessageAsync(MailMessage message)
```

| Parameter | Type | Description |
| --- | --- | --- |
| message | MailMessage | Mail message to be upload |

### Return Value {#return-value-4}

Task object, with delegate for this operation

### See Also {#see-also-4}

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessageAsync(string, MailMessage) {#appendmessageasync_11}

Uploads the mail message to the specified folder

```csharp
public Task<string> AppendMessageAsync(string folderName, MailMessage message)
```

| Parameter | Type | Description |
| --- | --- | --- |
| folderName | String | Folder that will receive the mail message |
| message | MailMessage | Mail message to be upload |

### Return Value {#return-value-5}

Task object, with delegate for this operation

### See Also {#see-also-5}

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessageAsync(string) {#appendmessageasync_10}

Uploads the mail message to the current folder If current folder hasn’t been specified default folder is used.

```csharp
public Task<string> AppendMessageAsync(string fileName)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fileName | String | File name (*.eml) of the mail message that will be uploaded |

### Return Value {#return-value-6}

Task object, with delegate for this operation

### See Also {#see-also-6}

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessageAsync(string, string) {#appendmessageasync_13}

Uploads the mail message to the specified folder

```csharp
public Task<string> AppendMessageAsync(string folderName, string fileName)
```

| Parameter | Type | Description |
| --- | --- | --- |
| folderName | String | Folder that will receive the mail message |
| fileName | String | File name (*.eml) of the mail message that will be uploaded |

### Return Value {#return-value-7}

Task object, with delegate for this operation

### See Also {#see-also-7}

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessageAsync(IConnection, MailMessage, CancellationToken) {#appendmessageasync_1}

Uploads the mail message to the current folder If current folder hasn’t been specified default folder is used.

```csharp
public Task<string> AppendMessageAsync(IConnection connection, MailMessage message, 
    CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| message | MailMessage | Mail message to be upload |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-8}

Task object, with delegate for this operation

### See Also {#see-also-8}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessageAsync(IConnection, string, MailMessage, CancellationToken) {#appendmessageasync_4}

Uploads the mail message to the specified folder

```csharp
public Task<string> AppendMessageAsync(IConnection connection, string folderName, 
    MailMessage message, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| folderName | String | Folder that will receive the mail message |
| message | MailMessage | Mail message to be upload |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-9}

Task object, with delegate for this operation

### See Also {#see-also-9}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessageAsync(IConnection, string, CancellationToken) {#appendmessageasync_7}

Uploads the mail message to the current folder If current folder hasn’t been specified default folder is used.

```csharp
public Task<string> AppendMessageAsync(IConnection connection, string fileName, 
    CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| fileName | String | File name (*.eml) of the mail message that will be uploaded |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-10}

Task object, with delegate for this operation

### See Also {#see-also-10}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessageAsync(IConnection, string, string, CancellationToken) {#appendmessageasync_6}

Uploads the mail message to the specified folder

```csharp
public Task<string> AppendMessageAsync(IConnection connection, string folderName, string fileName, 
    CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| folderName | String | Folder that will receive the mail message |
| fileName | String | File name (*.eml) of the mail message that will be uploaded |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-11}

Task object, with delegate for this operation

### See Also {#see-also-11}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessageAsync(MailMessage, CancellationToken) {#appendmessageasync_9}

Uploads the mail message to the current folder If current folder hasn’t been specified default folder is used.

```csharp
public Task<string> AppendMessageAsync(MailMessage message, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| message | MailMessage | Mail message to be upload |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-12}

Task object, with delegate for this operation

### See Also {#see-also-12}

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessageAsync(string, MailMessage, CancellationToken) {#appendmessageasync_12}

Uploads the mail message to the specified folder

```csharp
public Task<string> AppendMessageAsync(string folderName, MailMessage message, 
    CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| folderName | String | Folder that will receive the mail message |
| message | MailMessage | Mail message to be upload |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-13}

Task object, with delegate for this operation

### See Also {#see-also-13}

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessageAsync(string, CancellationToken) {#appendmessageasync_15}

Uploads the mail message to the current folder If current folder hasn’t been specified default folder is used.

```csharp
public Task<string> AppendMessageAsync(string fileName, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fileName | String | File name (*.eml) of the mail message that will be uploaded |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-14}

Task object, with delegate for this operation

### See Also {#see-also-14}

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessageAsync(string, string, CancellationToken) {#appendmessageasync_14}

Uploads the mail message to the specified folder

```csharp
public Task<string> AppendMessageAsync(string folderName, string fileName, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| folderName | String | Folder that will receive the mail message |
| fileName | String | File name (*.eml) of the mail message that will be uploaded |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-15}

Task object, with delegate for this operation

### See Also {#see-also-15}

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)
