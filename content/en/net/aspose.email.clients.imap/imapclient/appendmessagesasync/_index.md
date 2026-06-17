---
title: "ImapClient.AppendMessagesAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "ImapClient method. Uploads the mail messages to the current folder"
type: docs
url: "/net/aspose.email.clients.imap/imapclient/appendmessagesasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.imap/imapclient/appendmessagesasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:12:56+00:00"
---
## AppendMessagesAsync(IConnection, string, IEnumerable<MailMessage>) {#appendmessagesasync_2}

Uploads the mail messages to the current folder

```csharp
public Task<AppendMessagesResult> AppendMessagesAsync(IConnection connection, string folderName, 
    IEnumerable<MailMessage> messages)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| folderName | String | Folder that will receive the mail message |
| messages | IEnumerable`1 | Enumeration of email messages to be upload |

### Return Value {#return-value}

Task object, with delegate for this operation

### See Also {#see-also}

* class [AppendMessagesResult](../../appendmessagesresult/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessagesAsync(IEnumerable<MailMessage>) {#appendmessagesasync_4}

Uploads the mail message to the current folder If current folder hasn’t been specified default folder is used.

```csharp
public Task<AppendMessagesResult> AppendMessagesAsync(IEnumerable<MailMessage> messages)
```

| Parameter | Type | Description |
| --- | --- | --- |
| messages | IEnumerable`1 | Enumeration of email messages to be upload |

### Return Value {#return-value-1}

Task object, with delegate for this operation

### See Also {#see-also-1}

* class [AppendMessagesResult](../../appendmessagesresult/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessagesAsync(string, IEnumerable<MailMessage>) {#appendmessagesasync_6}

Uploads the mail messages to the current folder

```csharp
public Task<AppendMessagesResult> AppendMessagesAsync(string folderName, 
    IEnumerable<MailMessage> messages)
```

| Parameter | Type | Description |
| --- | --- | --- |
| folderName | String | Folder that will receive the mail message |
| messages | IEnumerable`1 | Enumeration of email messages to be upload |

### Return Value {#return-value-2}

Task object, with delegate for this operation

### See Also {#see-also-2}

* class [AppendMessagesResult](../../appendmessagesresult/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessagesAsync(IConnection, IEnumerable<MailMessage>, CancellationToken) {#appendmessagesasync_1}

Uploads the mail messages to the current folder If current folder hasn’t been specified default folder is used.

```csharp
public Task<AppendMessagesResult> AppendMessagesAsync(IConnection connection, 
    IEnumerable<MailMessage> messages, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| messages | IEnumerable`1 | Enumeration of email messages to be upload |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-3}

Task object, with delegate for this operation

### See Also {#see-also-3}

* class [AppendMessagesResult](../../appendmessagesresult/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessagesAsync(IConnection, string, IEnumerable<MailMessage>, CancellationToken) {#appendmessagesasync_3}

Uploads the mail messages to the current folder

```csharp
public Task<AppendMessagesResult> AppendMessagesAsync(IConnection connection, string folderName, 
    IEnumerable<MailMessage> messages, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| folderName | String | Folder that will receive the mail message |
| messages | IEnumerable`1 | Enumeration of email messages to be upload |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-4}

Task object, with delegate for this operation

### See Also {#see-also-4}

* class [AppendMessagesResult](../../appendmessagesresult/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessagesAsync(IEnumerable<MailMessage>, CancellationToken) {#appendmessagesasync_5}

Uploads the mail message to the current folder If current folder hasn’t been specified default folder is used.

```csharp
public Task<AppendMessagesResult> AppendMessagesAsync(IEnumerable<MailMessage> messages, 
    CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| messages | IEnumerable`1 | Enumeration of email messages to be upload |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-5}

Task object, with delegate for this operation

### See Also {#see-also-5}

* class [AppendMessagesResult](../../appendmessagesresult/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessagesAsync(string, IEnumerable<MailMessage>, CancellationToken) {#appendmessagesasync_7}

Uploads the mail messages to the current folder

```csharp
public Task<AppendMessagesResult> AppendMessagesAsync(string folderName, 
    IEnumerable<MailMessage> messages, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| folderName | String | Folder that will receive the mail message |
| messages | IEnumerable`1 | Enumeration of email messages to be upload |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-6}

Task object, with delegate for this operation

### See Also {#see-also-6}

* class [AppendMessagesResult](../../appendmessagesresult/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessagesAsync(IConnection, IEnumerable<MailMessage>) {#appendmessagesasync}

Uploads the mail messages to the current folder If current folder hasn’t been specified default folder is used.

```csharp
public Task<AppendMessagesResult> AppendMessagesAsync(IConnection connection, 
    IEnumerable<MailMessage> messages)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| messages | IEnumerable`1 | Enumeration of email messages to be upload |

### Return Value {#return-value-7}

Task object, with delegate for this operation

### See Also {#see-also-7}

* class [AppendMessagesResult](../../appendmessagesresult/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)
