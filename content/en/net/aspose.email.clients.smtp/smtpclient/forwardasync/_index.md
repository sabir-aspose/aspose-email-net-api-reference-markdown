---
title: "SmtpClient.ForwardAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "SmtpClient method. Forwards specified message to recipient"
type: docs
url: "/net/aspose.email.clients.smtp/smtpclient/forwardasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.smtp/smtpclient/forwardasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:19:14+00:00"
---
## ForwardAsync(IConnection, string, string, MailMessage) {#forwardasync_4}

Forwards specified message to recipient

```csharp
public Task ForwardAsync(IConnection connection, string sender, string recipient, 
    MailMessage message)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| sender | String | Sender of the forwarded message. |
| recipient | String | Recipient of the forwarded message. |
| message | MailMessage | The message for a forwarding. |

### Return Value {#return-value}

Task object, with delegate for this operation

### See Also {#see-also}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## ForwardAsync(IConnection, string, MailAddressCollection, MailMessage) {#forwardasync}

Forwards specified message to recipient

```csharp
public Task ForwardAsync(IConnection connection, string sender, MailAddressCollection recipients, 
    MailMessage message)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| sender | String | Sender of the forwarded message. |
| recipients | MailAddressCollection | Recipients of the forwarded message. |
| message | MailMessage | The message for a forwarding. |

### Return Value {#return-value-1}

Task object, with delegate for this operation

### See Also {#see-also-1}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailAddressCollection](../../../aspose.email/mailaddresscollection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## ForwardAsync(string, string, MailMessage) {#forwardasync_10}

Forwards specified message to recipient

```csharp
public Task ForwardAsync(string sender, string recipient, MailMessage message)
```

| Parameter | Type | Description |
| --- | --- | --- |
| sender | String | Sender of the forwarded message. |
| recipient | String | Recipient of the forwarded message. |
| message | MailMessage | The message for a forwarding. |

### Return Value {#return-value-2}

Task object, with delegate for this operation

### See Also {#see-also-2}

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## ForwardAsync(string, MailAddressCollection, MailMessage) {#forwardasync_6}

Forwards specified message to recipient

```csharp
public Task ForwardAsync(string sender, MailAddressCollection recipients, MailMessage message)
```

| Parameter | Type | Description |
| --- | --- | --- |
| sender | String | Sender of the forwarded message. |
| recipients | MailAddressCollection | Recipients of the forwarded message. |
| message | MailMessage | The message for a forwarding. |

### Return Value {#return-value-3}

Task object, with delegate for this operation

### See Also {#see-also-3}

* class [MailAddressCollection](../../../aspose.email/mailaddresscollection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## ForwardAsync(IConnection, string, MailAddressCollection, Stream) {#forwardasync_2}

Forwards specified message to recipient

```csharp
public Task ForwardAsync(IConnection connection, string sender, MailAddressCollection recipients, 
    Stream messageStream)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| sender | String | Sender of the forwarded message. |
| recipients | MailAddressCollection | Recipients of the forwarded message. |
| messageStream | Stream | The stream that represents message in eml format. |

### Return Value {#return-value-4}

Task object, with delegate for this operation

### See Also {#see-also-4}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailAddressCollection](../../../aspose.email/mailaddresscollection/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## ForwardAsync(string, MailAddressCollection, Stream) {#forwardasync_8}

Forwards specified message to recipient

```csharp
public Task ForwardAsync(string sender, MailAddressCollection recipients, Stream messageStream)
```

| Parameter | Type | Description |
| --- | --- | --- |
| sender | String | Sender of the forwarded message. |
| recipients | MailAddressCollection | Recipients of the forwarded message. |
| messageStream | Stream | The stream that represents message in eml format. |

### Return Value {#return-value-5}

Task object, with delegate for this operation

### See Also {#see-also-5}

* class [MailAddressCollection](../../../aspose.email/mailaddresscollection/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## ForwardAsync(IConnection, string, string, MailMessage, CancellationToken) {#forwardasync_5}

Forwards specified message to recipient

```csharp
public Task ForwardAsync(IConnection connection, string sender, string recipient, 
    MailMessage message, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| sender | String | Sender of the forwarded message. |
| recipient | String | Recipient of the forwarded message. |
| message | MailMessage | The message for a forwarding. |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-6}

Task object, with delegate for this operation

### See Also {#see-also-6}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## ForwardAsync(IConnection, string, MailAddressCollection, MailMessage, CancellationToken) {#forwardasync_1}

Forwards specified message to recipient

```csharp
public Task ForwardAsync(IConnection connection, string sender, MailAddressCollection recipients, 
    MailMessage message, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| sender | String | Sender of the forwarded message. |
| recipients | MailAddressCollection | Recipients of the forwarded message. |
| message | MailMessage | The message for a forwarding. |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-7}

Task object, with delegate for this operation

### See Also {#see-also-7}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailAddressCollection](../../../aspose.email/mailaddresscollection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## ForwardAsync(string, string, MailMessage, CancellationToken) {#forwardasync_11}

Forwards specified message to recipient

```csharp
public Task ForwardAsync(string sender, string recipient, MailMessage message, 
    CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| sender | String | Sender of the forwarded message. |
| recipient | String | Recipient of the forwarded message. |
| message | MailMessage | The message for a forwarding. |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-8}

Task object, with delegate for this operation

### See Also {#see-also-8}

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## ForwardAsync(string, MailAddressCollection, MailMessage, CancellationToken) {#forwardasync_7}

Forwards specified message to recipient

```csharp
public Task ForwardAsync(string sender, MailAddressCollection recipients, MailMessage message, 
    CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| sender | String | Sender of the forwarded message. |
| recipients | MailAddressCollection | Recipients of the forwarded message. |
| message | MailMessage | The message for a forwarding. |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-9}

Task object, with delegate for this operation

### See Also {#see-also-9}

* class [MailAddressCollection](../../../aspose.email/mailaddresscollection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## ForwardAsync(IConnection, string, MailAddressCollection, Stream, CancellationToken) {#forwardasync_3}

Forwards specified message to recipient

```csharp
public Task ForwardAsync(IConnection connection, string sender, MailAddressCollection recipients, 
    Stream messageStream, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| sender | String | Sender of the forwarded message. |
| recipients | MailAddressCollection | Recipients of the forwarded message. |
| messageStream | Stream | The stream that represents message in eml format. |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-10}

Task object, with delegate for this operation

### See Also {#see-also-10}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailAddressCollection](../../../aspose.email/mailaddresscollection/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## ForwardAsync(string, MailAddressCollection, Stream, CancellationToken) {#forwardasync_9}

Forwards specified message to recipient

```csharp
public Task ForwardAsync(string sender, MailAddressCollection recipients, Stream messageStream, 
    CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| sender | String | Sender of the forwarded message. |
| recipients | MailAddressCollection | Recipients of the forwarded message. |
| messageStream | Stream | The stream that represents message in eml format. |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-11}

Task object, with delegate for this operation

### See Also {#see-also-11}

* class [MailAddressCollection](../../../aspose.email/mailaddresscollection/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)
