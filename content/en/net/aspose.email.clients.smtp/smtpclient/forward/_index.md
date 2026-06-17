---
title: "SmtpClient.Forward"
second_title: "Aspose.Email for .NET API Reference"
description: "SmtpClient method. Forwards specified message to recipient"
type: docs
url: "/net/aspose.email.clients.smtp/smtpclient/forward/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.smtp/smtpclient/forward/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:19:13+00:00"
---
## Forward(IConnection, string, string, MailMessage) {#forward_2}

Forwards specified message to recipient

```csharp
public void Forward(IConnection connection, string sender, string recipient, MailMessage message)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| sender | String | Sender of the forwarded message. |
| recipient | String | Recipient of the forwarded message. |
| message | MailMessage | The message for a forwarding. |

### See Also {#see-also}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## Forward(IConnection, string, MailAddressCollection, MailMessage) {#forward}

Forwards specified message to recipient

```csharp
public void Forward(IConnection connection, string sender, MailAddressCollection recipients, 
    MailMessage message)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| sender | String | Sender of the forwarded message. |
| recipients | MailAddressCollection | Recipients of the forwarded message. |
| message | MailMessage | The message for a forwarding. |

### See Also {#see-also-1}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailAddressCollection](../../../aspose.email/mailaddresscollection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## Forward(string, string, MailMessage) {#forward_5}

Forwards specified message to recipient

```csharp
public void Forward(string sender, string recipient, MailMessage message)
```

| Parameter | Type | Description |
| --- | --- | --- |
| sender | String | Sender of the forwarded message. |
| recipient | String | Recipient of the forwarded message. |
| message | MailMessage | The message for a forwarding. |

### See Also {#see-also-2}

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## Forward(string, MailAddressCollection, MailMessage) {#forward_3}

Forwards specified message to recipient

```csharp
public void Forward(string sender, MailAddressCollection recipients, MailMessage message)
```

| Parameter | Type | Description |
| --- | --- | --- |
| sender | String | Sender of the forwarded message. |
| recipients | MailAddressCollection | Recipients of the forwarded message. |
| message | MailMessage | The message for a forwarding. |

### See Also {#see-also-3}

* class [MailAddressCollection](../../../aspose.email/mailaddresscollection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## Forward(IConnection, string, MailAddressCollection, Stream) {#forward_1}

Forwards specified message to recipient

```csharp
public void Forward(IConnection connection, string sender, MailAddressCollection recipients, 
    Stream messageStream)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| sender | String | Sender of the forwarded message. |
| recipients | MailAddressCollection | Recipients of the forwarded message. |
| messageStream | Stream | The stream that represents message in eml format. |

### See Also {#see-also-4}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailAddressCollection](../../../aspose.email/mailaddresscollection/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## Forward(string, MailAddressCollection, Stream) {#forward_4}

Forwards specified message to recipient

```csharp
public void Forward(string sender, MailAddressCollection recipients, Stream messageStream)
```

| Parameter | Type | Description |
| --- | --- | --- |
| sender | String | Sender of the forwarded message. |
| recipients | MailAddressCollection | Recipients of the forwarded message. |
| messageStream | Stream | The stream that represents message in eml format. |

### See Also {#see-also-5}

* class [MailAddressCollection](../../../aspose.email/mailaddresscollection/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)
