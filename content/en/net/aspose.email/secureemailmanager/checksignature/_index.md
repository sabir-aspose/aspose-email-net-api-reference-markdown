---
title: "SecureEmailManager.CheckSignature"
second_title: "Aspose.Email for .NET API Reference"
description: "SecureEmailManager method. Checking signature MapiMessage"
type: docs
url: "/net/aspose.email/secureemailmanager/checksignature/"
source_url: "https://reference.aspose.com/email/net/aspose.email/secureemailmanager/checksignature/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:57:06+00:00"
---
## CheckSignature(MapiMessage) {#checksignature_3}

Checking signature MapiMessage.

```csharp
public SmimeResult CheckSignature(MapiMessage msg)
```

| Parameter | Type | Description |
| --- | --- | --- |
| msg | MapiMessage | The MapiMessage to check. |

### Return Value {#return-value}

Result of checking[`SmimeResult`](../../smimeresult/)

### See Also {#see-also}

* class [SmimeResult](../../smimeresult/)
* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* class [SecureEmailManager](../)
* namespace [Aspose.Email](../../secureemailmanager/)
* assembly [Aspose.Email](../../../)

---

## CheckSignature(MapiMessage, X509Certificate2) {#checksignature_4}

Checking signature MapiMessage.

```csharp
public SmimeResult CheckSignature(MapiMessage msg, X509Certificate2 certificateForDecrypt)
```

| Parameter | Type | Description |
| --- | --- | --- |
| msg | MapiMessage | The MapiMessage to check. |
| certificateForDecrypt | X509Certificate2 | The certificate to decrypt the MapiMessage if it is encrypted. |

### Return Value {#return-value-1}

Result of checking[`SmimeResult`](../../smimeresult/)

### See Also {#see-also-1}

* class [SmimeResult](../../smimeresult/)
* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* class [SecureEmailManager](../)
* namespace [Aspose.Email](../../secureemailmanager/)
* assembly [Aspose.Email](../../../)

---

## CheckSignature(MapiMessage, X509Certificate2, X509Store) {#checksignature_5}

Checking signature MapiMessage.

```csharp
public SmimeResult CheckSignature(MapiMessage msg, X509Certificate2 certificateForDecrypt, 
    X509Store store)
```

| Parameter | Type | Description |
| --- | --- | --- |
| msg | MapiMessage | The MapiMessage to check. |
| certificateForDecrypt | X509Certificate2 | The certificate to decrypt the MapiMessage if it is encrypted. |
| store | X509Store | Store to look up encryption certificates, if null then X509Store(StoreLocation.CurrentUser) is used. |

### Return Value {#return-value-2}

Result of checking[`SmimeResult`](../../smimeresult/)

### See Also {#see-also-2}

* class [SmimeResult](../../smimeresult/)
* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* class [SecureEmailManager](../)
* namespace [Aspose.Email](../../secureemailmanager/)
* assembly [Aspose.Email](../../../)

---

## CheckSignature(MailMessage) {#checksignature}

Checking signature MailMessage.

```csharp
public SmimeResult CheckSignature(MailMessage msg)
```

| Parameter | Type | Description |
| --- | --- | --- |
| msg | MailMessage | The MailMessage to check. |

### Return Value {#return-value-3}

Result of checking[`SmimeResult`](../../smimeresult/)

### See Also {#see-also-3}

* class [SmimeResult](../../smimeresult/)
* class [MailMessage](../../mailmessage/)
* class [SecureEmailManager](../)
* namespace [Aspose.Email](../../secureemailmanager/)
* assembly [Aspose.Email](../../../)

---

## CheckSignature(MailMessage, X509Certificate2) {#checksignature_1}

Checking signature MailMessage.

```csharp
public SmimeResult CheckSignature(MailMessage msg, X509Certificate2 certificateForDecrypt)
```

| Parameter | Type | Description |
| --- | --- | --- |
| msg | MailMessage | The MailMessage to check. |
| certificateForDecrypt | X509Certificate2 | The certificate to decrypt the MailMessage if it is encrypted. |

### Return Value {#return-value-4}

Result of checking[`SmimeResult`](../../smimeresult/)

### See Also {#see-also-4}

* class [SmimeResult](../../smimeresult/)
* class [MailMessage](../../mailmessage/)
* class [SecureEmailManager](../)
* namespace [Aspose.Email](../../secureemailmanager/)
* assembly [Aspose.Email](../../../)

---

## CheckSignature(MailMessage, X509Certificate2, X509Store) {#checksignature_2}

Checking signature MailMessage.

```csharp
public SmimeResult CheckSignature(MailMessage msg, X509Certificate2 certificateForDecrypt, 
    X509Store store)
```

| Parameter | Type | Description |
| --- | --- | --- |
| msg | MailMessage | The MailMessage to check. |
| certificateForDecrypt | X509Certificate2 | The certificate to decrypt the MailMessage if it is encrypted. |
| store | X509Store | Store to look up encryption certificates, if null then X509Store(StoreLocation.CurrentUser) is used. |

### Return Value {#return-value-5}

Result of checking[`SmimeResult`](../../smimeresult/)

### See Also {#see-also-5}

* class [SmimeResult](../../smimeresult/)
* class [MailMessage](../../mailmessage/)
* class [SecureEmailManager](../)
* namespace [Aspose.Email](../../secureemailmanager/)
* assembly [Aspose.Email](../../../)
