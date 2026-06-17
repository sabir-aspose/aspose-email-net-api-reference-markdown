---
title: "IGmailClient.AppendMessage"
second_title: "Aspose.Email for .NET API Reference"
description: "IGmailClient method. Directly appends a message into INBOX similar to IMAP APPEND bypassing most scanning and classification. Does not send a message"
type: docs
url: "/net/aspose.email.clients.google/igmailclient/appendmessage/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.google/igmailclient/appendmessage/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:07:07+00:00"
---
## AppendMessage(MailMessage) {#appendmessage}

Directly appends a message into INBOX similar to IMAP APPEND, bypassing most scanning and classification. Does not send a message.

```csharp
public string AppendMessage(MailMessage msg)
```

| Parameter | Type | Description |
| --- | --- | --- |
| msg | MailMessage | MailMerssage that will be appended. |

### Return Value {#return-value}

The Id of appended message.

### See Also {#see-also}

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IGmailClient](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessage(MailMessage, string) {#appendmessage_1}

Directly appends a message into only this user’s mailbox similar to IMAP APPEND, bypassing most scanning and classification. Does not send a message.

```csharp
public string AppendMessage(MailMessage msg, string labelName)
```

| Parameter | Type | Description |
| --- | --- | --- |
| msg | MailMessage | MailMerssage that will be appended. |
| labelName | String | The name of Label that will be appplied to appended message.If name null or empty then label INBOX will be applied. |

### Return Value {#return-value-1}

The Id of appended message.

### See Also {#see-also-1}

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IGmailClient](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclient/)
* assembly [Aspose.Email](../../../)
