---
title: "MapiContact.FromVCard"
second_title: "Aspose.Email for .NET API Reference"
description: "MapiContact method. Reads MapiContact from the specified vCard file The supported vCard versions are 2.1 and 3.0"
type: docs
url: "/net/aspose.email.mapi/mapicontact/fromvcard/"
source_url: "https://reference.aspose.com/email/net/aspose.email.mapi/mapicontact/fromvcard/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:26:37+00:00"
---
## FromVCard(string) {#fromvcard_3}

Reads [`MapiContact`](../) from the specified vCard file The supported vCard versions are 2.1 and 3.0

```csharp
public static MapiContact FromVCard(string filePath)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String | A file name to read from |

### Return Value {#return-value}

A read [`MapiContact`](../)

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| ArgumentException | *filePath* is `null` or `empty` |

### See Also {#see-also}

* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)

---

## FromVCard(string, VCardLoadOptions) {#fromvcard_4}

Reads [`MapiContact`](../) from the specified vCard file The supported vCard versions are 2.1 and 3.0

```csharp
public static MapiContact FromVCard(string filePath, VCardLoadOptions options)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String | A file name to read from |
| options | VCardLoadOptions | Additional options when loading a VCardContact |

### Return Value {#return-value-1}

A read [`MapiContact`](../)

### Exceptions {#exceptions-1}

| exception | condition |
| --- | --- |
| ArgumentException | *filePath* is `null` or `empty` |

### See Also {#see-also-1}

* class [VCardLoadOptions](../../../aspose.email.personalinfo.vcard/vcardloadoptions/)
* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)

---

## FromVCard(Stream) {#fromvcard}

Reads [`MapiContact`](../) from the specified stream containing vCard. The supported vCard versions are 2.1 and 3.0

```csharp
public static MapiContact FromVCard(Stream stream)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | Stream | A stream to read from |

### Return Value {#return-value-2}

A read [`MapiContact`](../)

### Exceptions {#exceptions-2}

| exception | condition |
| --- | --- |
| ArgumentNullException | *stream* is `null` |
| NotSupportedException | *stream* does not support reading |

### See Also {#see-also-2}

* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)

---

## FromVCard(Stream, VCardLoadOptions) {#fromvcard_1}

Reads [`MapiContact`](../) from the specified stream containing vCard. The supported vCard versions are 2.1 and 3.0

```csharp
public static MapiContact FromVCard(Stream stream, VCardLoadOptions options)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | Stream | A stream to read from |
| options | VCardLoadOptions | Additional options when loading a VCardContact |

### Return Value {#return-value-3}

A read [`MapiContact`](../)

### Exceptions {#exceptions-3}

| exception | condition |
| --- | --- |
| ArgumentNullException | *stream* is `null` |
| NotSupportedException | *stream* does not support reading |

### See Also {#see-also-3}

* class [VCardLoadOptions](../../../aspose.email.personalinfo.vcard/vcardloadoptions/)
* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)
