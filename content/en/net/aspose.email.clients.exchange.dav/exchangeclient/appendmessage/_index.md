---
title: "ExchangeClient.AppendMessage"
second_title: "Aspose.Email for .NET API Reference"
description: "ExchangeClient method. Uploads the mail message to the specified folder"
type: docs
url: "/net/aspose.email.clients.exchange.dav/exchangeclient/appendmessage/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.dav/exchangeclient/appendmessage/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:53:59+00:00"
---
## AppendMessage(string, MailMessage) {#appendmessage}

Uploads the mail message to the specified folder

```csharp
public string AppendMessage(string folder, MailMessage message)
```

| Parameter | Type | Description |
| --- | --- | --- |
| folder | String | A folder to which message is uploaded |
| message | MailMessage | A message to upload |

### Return Value {#return-value}

An uri of created message

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | A folder is not specified |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *message* is `null` |

### See Also {#see-also}

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessage(string, MailMessage, bool) {#appendmessage_1}

Uploads the mail message to the specified folder

```csharp
public string AppendMessage(string folder, MailMessage message, bool markAsSent)
```

| Parameter | Type | Description |
| --- | --- | --- |
| folder | String | An uri of folder to which message is uploaded |
| message | MailMessage | A message to upload |
| markAsSent | Boolean | A value indicating whether the message should be appended as a sent message or a draft. |

### Return Value {#return-value-1}

An uri of created message

### Exceptions {#exceptions-1}

| exception | condition |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | A folder is not specified |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *message* is `null` |

### See Also {#see-also-1}

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)
