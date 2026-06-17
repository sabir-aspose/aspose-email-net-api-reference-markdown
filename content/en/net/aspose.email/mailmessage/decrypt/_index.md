---
title: "MailMessage.Decrypt"
second_title: "Aspose.Email for .NET API Reference"
description: "MailMessage method. Decrypts this message"
type: docs
url: "/net/aspose.email/mailmessage/decrypt/"
source_url: "https://reference.aspose.com/email/net/aspose.email/mailmessage/decrypt/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:54:48+00:00"
---
## Decrypt() {#decrypt}

Decrypts this message

```csharp
public virtual MailMessage Decrypt()
```

### Return Value {#return-value}

Decrypted E-mail message

## Remarks {#remarks}

Method searches the current user and computer My stores for the appropriate certificate and private key.

### See Also {#see-also}

* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)

---

## Decrypt(X509Certificate2) {#decrypt_1}

Decrypts this message

```csharp
public virtual MailMessage Decrypt(X509Certificate2 certificate)
```

| Parameter | Type | Description |
| --- | --- | --- |
| certificate | X509Certificate2 | System.Security.Cryptography.X509Certificates.X509Certificate2 |

### Return Value {#return-value-1}

E-mail message

### See Also {#see-also-1}

* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)
