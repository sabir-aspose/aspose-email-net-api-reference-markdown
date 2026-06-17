---
title: "IEWSClient.AppendMessage"
second_title: "Aspose.Email for .NET API Reference"
description: "IEWSClient method. Uploads the mail message to the specified folder"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iewsclient/appendmessage/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iewsclient/appendmessage/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:57:55+00:00"
---
## AppendMessage(MapiMessage) {#appendmessage_1}

Uploads the mail message to the specified folder

```csharp
public string AppendMessage(MapiMessage mapiMessage)
```

| Parameter | Type | Description |
| --- | --- | --- |
| mapiMessage | MapiMessage | A message to upload |

### Return Value {#return-value}

An uri of created message

### See Also {#see-also}

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessage(MapiMessage, bool) {#appendmessage_2}

Uploads the mail message to the specified folder

```csharp
public string AppendMessage(MapiMessage mapiMessage, bool markAsSent)
```

| Parameter | Type | Description |
| --- | --- | --- |
| mapiMessage | MapiMessage | A message to upload |
| markAsSent | Boolean | A value indicating whether the message should be appended as a sent message or a draft. |

### Return Value {#return-value-1}

An uri of created message

### See Also {#see-also-1}

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessage(string, MapiMessage, bool) {#appendmessage_4}

Uploads the mail message to the specified folder

```csharp
public string AppendMessage(string folderUri, MapiMessage mapiMessage, bool markAsSent)
```

| Parameter | Type | Description |
| --- | --- | --- |
| folderUri | String | A folder URI to which message is uploaded. |
| mapiMessage | MapiMessage | A message to upload |
| markAsSent | Boolean | A value indicating whether the message should be appended as a sent message or a draft. |

### Return Value {#return-value-2}

An uri of created message

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | A folder is not specified |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *mapiMessage* is `null` |

### See Also {#see-also-2}

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessage(MailMessage) {#appendmessage}

Uploads the mail message to the Inbox folder

```csharp
public string AppendMessage(MailMessage message)
```

| Parameter | Type | Description |
| --- | --- | --- |
| message | MailMessage | A message to upload |

### Return Value {#return-value-3}

An uri of created message

### See Also {#see-also-3}

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessage(string, MailMessage) {#appendmessage_3}

Uploads the mail message to the specified folder

```csharp
public string AppendMessage(string folderUri, MailMessage message)
```

| Parameter | Type | Description |
| --- | --- | --- |
| folderUri | String | A folder URI to which message is uploaded. |
| message | MailMessage | A message to upload |

### Return Value {#return-value-4}

An uri of created message

### See Also {#see-also-4}

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)
