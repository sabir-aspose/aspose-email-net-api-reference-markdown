---
title: "MailMessage.CheckSignature"
second_title: "Aspose.Email for .NET API Reference"
description: "MailMessage method. Checks the signature of the specified eml file"
type: docs
url: "/net/aspose.email/mailmessage/checksignature/"
source_url: "https://reference.aspose.com/email/net/aspose.email/mailmessage/checksignature/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:54:45+00:00"
---
## CheckSignature(string) {#checksignature_1}

Checks the signature of the specified eml file.

```csharp
public static bool CheckSignature(string fileName)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fileName | String | A file name (eml). |

### Return Value {#return-value}

`True` if signature is valid; otherwise, `false`.

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| ArgumentException | *fileName* is `null` or `empty`. |
| FileNotFoundException | The specified *fileName* doesn’t exist. |
| NotSupportedException | Signature type is not supported. |
| InvalidOperationException | Mail message is not signed or signature type is not specified. |

### See Also {#see-also}

* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)

---

## CheckSignature(Stream) {#checksignature}

Checks the signature of the specified eml message.

```csharp
public static bool CheckSignature(Stream stream)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | Stream | A stream containing the message in eml format. |

### Return Value {#return-value-1}

`True` if signature is valid; otherwise, `false`.

### Exceptions {#exceptions-1}

| exception | condition |
| --- | --- |
| ArgumentNullException | *stream* is `null`. |
| NotSupportedException | Signature type is not supported. |
| InvalidOperationException | Mail message is not signed or signature type is not specified. |

### See Also {#see-also-1}

* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)

---

## CheckSignature() {#checksignature-1}

Checking signature exsisting MailMessage.

```csharp
public virtual X509Certificate2[] CheckSignature()
```

### Return Value {#return-value-2}

X.509 signers certificates

### Exceptions {#exceptions-2}

| exception | condition |
| --- | --- |
| InvalidOperationException | Throws if Mail message is not signed or signature is not verified. |

### See Also {#see-also-2}

* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)
