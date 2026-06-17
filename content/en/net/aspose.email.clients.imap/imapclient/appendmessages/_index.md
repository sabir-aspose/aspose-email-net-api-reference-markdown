---
title: "ImapClient.AppendMessages"
second_title: "Aspose.Email for .NET API Reference"
description: "ImapClient method. Uploads the mail message to the current folder If current folder hasnt been specified default folder is used"
type: docs
url: "/net/aspose.email.clients.imap/imapclient/appendmessages/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.imap/imapclient/appendmessages/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:12:55+00:00"
---
## AppendMessages(IConnection, IEnumerable<MailMessage>) {#appendmessages}

Uploads the mail message to the current folder If current folder hasn’t been specified default folder is used.

```csharp
public AppendMessagesResult AppendMessages(IConnection connection, 
    IEnumerable<MailMessage> messages)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| messages | IEnumerable`1 | Enumeration of email messages to be upload |

### Return Value {#return-value}

An unique id of appended message

### See Also {#see-also}

* class [AppendMessagesResult](../../appendmessagesresult/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessages(IConnection, string, IEnumerable<MailMessage>) {#appendmessages_1}

Uploads the mail message to the specified folder

```csharp
public AppendMessagesResult AppendMessages(IConnection connection, string folderName, 
    IEnumerable<MailMessage> messages)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| folderName | String | Folder that will receive the mail message |
| messages | IEnumerable`1 | Enumeration of email messages to be upload |

### Return Value {#return-value-1}

An unique id of appended message

### See Also {#see-also-1}

* class [AppendMessagesResult](../../appendmessagesresult/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessages(IEnumerable<MailMessage>) {#appendmessages_2}

Uploads the mail message to the current folder If current folder hasn’t been specified default folder is used.

```csharp
public AppendMessagesResult AppendMessages(IEnumerable<MailMessage> messages)
```

| Parameter | Type | Description |
| --- | --- | --- |
| messages | IEnumerable`1 | Enumeration of email messages to be upload |

### Return Value {#return-value-2}

An unique id of appended message

### See Also {#see-also-2}

* class [AppendMessagesResult](../../appendmessagesresult/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessages(string, IEnumerable<MailMessage>) {#appendmessages_3}

Uploads the mail message to the specified folder

```csharp
public AppendMessagesResult AppendMessages(string folderName, IEnumerable<MailMessage> messages)
```

| Parameter | Type | Description |
| --- | --- | --- |
| folderName | String | Folder that will receive the mail message |
| messages | IEnumerable`1 | Enumeration of email messages to be upload |

### Return Value {#return-value-3}

An unique id of appended message

### See Also {#see-also-3}

* class [AppendMessagesResult](../../appendmessagesresult/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)
