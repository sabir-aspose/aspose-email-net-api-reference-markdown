---
title: "ImapClient.FetchMessage"
second_title: "Aspose.Email for .NET API Reference"
description: "ImapClient method. Fetches the message"
type: docs
url: "/net/aspose.email.clients.imap/imapclient/fetchmessage/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.imap/imapclient/fetchmessage/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:13:32+00:00"
---
## FetchMessage(IConnection, int) {#fetchmessage}

Fetches the message

```csharp
public MailMessage FetchMessage(IConnection connection, int sequenceNumber)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| sequenceNumber | Int32 | The sequence number of message |

### Return Value {#return-value}

[`MailMessage`](../../../aspose.email/mailmessage/) that represents e-mail message

### See Also {#see-also}

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## FetchMessage(IConnection, int, bool) {#fetchmessage_1}

Fetches the message

```csharp
public MailMessage FetchMessage(IConnection connection, int sequenceNumber, bool ignoreAttachment)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| sequenceNumber | Int32 | The sequence number of message |
| ignoreAttachment | Boolean | A value that defines whether the attachments should not be loaded. If it is set to `true`, then only message headers, message body and attachment information are fetched. Attachment content is not loaded |

### Return Value {#return-value-1}

[`MailMessage`](../../../aspose.email/mailmessage/) that represents e-mail message

### See Also {#see-also-1}

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## FetchMessage(int) {#fetchmessage_3}

Fetches the message

```csharp
public MailMessage FetchMessage(int sequenceNumber)
```

| Parameter | Type | Description |
| --- | --- | --- |
| sequenceNumber | Int32 | The sequence number of message |

### Return Value {#return-value-2}

[`MailMessage`](../../../aspose.email/mailmessage/) that represents e-mail message

### See Also {#see-also-2}

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## FetchMessage(int, bool) {#fetchmessage_4}

Fetches the message

```csharp
public MailMessage FetchMessage(int sequenceNumber, bool ignoreAttachment)
```

| Parameter | Type | Description |
| --- | --- | --- |
| sequenceNumber | Int32 | The sequence number of message |
| ignoreAttachment | Boolean | A value that defines whether the attachments should not be loaded. If it is set to `true`, then only message headers, message body and attachment information are fetched. Attachment content is not loaded |

### Return Value {#return-value-3}

[`MailMessage`](../../../aspose.email/mailmessage/) that represents e-mail message

### See Also {#see-also-3}

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## FetchMessage(IConnection, string) {#fetchmessage_2}

Fetches the message

```csharp
public MailMessage FetchMessage(IConnection connection, string uniqueId)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| uniqueId | String | The unique id of message |

### Return Value {#return-value-4}

[`MailMessage`](../../../aspose.email/mailmessage/) that represents e-mail message

### See Also {#see-also-4}

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## FetchMessage(string) {#fetchmessage_5}

Fetches the message

```csharp
public MailMessage FetchMessage(string uniqueId)
```

| Parameter | Type | Description |
| --- | --- | --- |
| uniqueId | String | The unique id of message |

### Return Value {#return-value-5}

[`MailMessage`](../../../aspose.email/mailmessage/) that represents e-mail message

### See Also {#see-also-5}

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)
