---
title: "VCardContact.Load"
second_title: "Aspose.Email for .NET API Reference"
description: "VCardContact method. Reads VCardContact from the specified vCard file The supported vCard versions are 2.1 and 3.0"
type: docs
url: "/net/aspose.email.personalinfo.vcard/vcardcontact/load/"
source_url: "https://reference.aspose.com/email/net/aspose.email.personalinfo.vcard/vcardcontact/load/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:35:30+00:00"
---
## Load(string) {#load_3}

Reads [`VCardContact`](../) from the specified vCard file The supported vCard versions are 2.1 and 3.0

```csharp
public static VCardContact Load(string filePath)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String | A file name to read from |

### Return Value {#return-value}

A read [`VCardContact`](../)

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| ArgumentException | *filePath* is `null` or `empty` |

### See Also {#see-also}

* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)

---

## Load(string, VCardLoadOptions) {#load_4}

Reads [`VCardContact`](../) from the specified vCard file The supported vCard versions are 2.1 and 3.0

```csharp
public static VCardContact Load(string filePath, VCardLoadOptions options)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String | Source file |
| options | VCardLoadOptions | Additional options when loading a VCardContact |

### Return Value {#return-value-1}

List of contacts

### Exceptions {#exceptions-1}

| exception | condition |
| --- | --- |
| ArgumentException | Throws if filePath is null or empty |

### See Also {#see-also-1}

* class [VCardLoadOptions](../../vcardloadoptions/)
* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)

---

## Load(Stream) {#load}

Reads [`VCardContact`](../) from the specified stream containing vCard. The supported vCard versions are 2.1 and 3.0

```csharp
public static VCardContact Load(Stream stream)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | Stream | A stream to read from |

### Return Value {#return-value-2}

A read [`VCardContact`](../)

### Exceptions {#exceptions-2}

| exception | condition |
| --- | --- |
| ArgumentNullException | *stream* is `null` |
| NotSupportedException | *stream* does not support reading |

### See Also {#see-also-2}

* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)

---

## Load(Stream, VCardLoadOptions) {#load_1}

Reads [`VCardContact`](../) from the specified stream containing vCard. The supported vCard versions are 2.1 and 3.0

```csharp
public static VCardContact Load(Stream stream, VCardLoadOptions options)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | Stream | A stream to read from |
| options | VCardLoadOptions | Additional options when loading a VCardContact |

### Return Value {#return-value-3}

A read [`VCardContact`](../)

### Exceptions {#exceptions-3}

| exception | condition |
| --- | --- |
| ArgumentNullException | *stream* is `null` |
| NotSupportedException | *stream* does not support reading |

### See Also {#see-also-3}

* class [VCardLoadOptions](../../vcardloadoptions/)
* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)
