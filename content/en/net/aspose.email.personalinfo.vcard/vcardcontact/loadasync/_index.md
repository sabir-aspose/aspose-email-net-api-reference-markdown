---
title: "VCardContact.LoadAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "VCardContact method. Reads VCardContact from the specified stream containing vCard. The supported vCard versions are 2.1 and 3.0"
type: docs
url: "/net/aspose.email.personalinfo.vcard/vcardcontact/loadasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.personalinfo.vcard/vcardcontact/loadasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:35:32+00:00"
---
## LoadAsync(Stream, CancellationToken) {#loadasync_1}

Reads [`VCardContact`](../) from the specified stream containing vCard. The supported vCard versions are 2.1 and 3.0

```csharp
public static Task<VCardContact> LoadAsync(Stream stream, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | Stream | A stream to read from |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value}

A read [`VCardContact`](../)

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| ArgumentNullException | *stream* is `null` |
| NotSupportedException | *stream* does not support reading |

### See Also {#see-also}

* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)

---

## LoadAsync(string, CancellationToken) {#loadasync_3}

Reads [`VCardContact`](../) from the specified vCard file The supported vCard versions are 2.1 and 3.0

```csharp
public static Task<VCardContact> LoadAsync(string filePath, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String | A file name to read from |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-1}

A read [`VCardContact`](../)

### Exceptions {#exceptions-1}

| exception | condition |
| --- | --- |
| ArgumentException | *filePath* is `null` or `empty` |

### See Also {#see-also-1}

* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)

---

## LoadAsync(Stream, VCardLoadOptions, CancellationToken) {#loadasync}

Reads [`VCardContact`](../) from the specified stream containing vCard. The supported vCard versions are 2.1 and 3.0

```csharp
public static Task<VCardContact> LoadAsync(Stream stream, VCardLoadOptions options, 
    CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | Stream | A stream to read from |
| options | VCardLoadOptions | Additional options when loading a VCardContact list |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-2}

A read [`VCardContact`](../)

### Exceptions {#exceptions-2}

| exception | condition |
| --- | --- |
| ArgumentNullException | *stream* is `null` |
| NotSupportedException | *stream* does not support reading |

### See Also {#see-also-2}

* class [VCardLoadOptions](../../vcardloadoptions/)
* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)

---

## LoadAsync(string, VCardLoadOptions, CancellationToken) {#loadasync_2}

Reads [`VCardContact`](../) from the specified vCard file The supported vCard versions are 2.1 and 3.0

```csharp
public static Task<VCardContact> LoadAsync(string filePath, VCardLoadOptions options, 
    CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String | A file name to read from |
| token | VCardLoadOptions | Propagates notification that operations should be canceled. |
| options | CancellationToken | Additional options when loading a VCardContact list |

### Return Value {#return-value-3}

A read [`VCardContact`](../)

### Exceptions {#exceptions-3}

| exception | condition |
| --- | --- |
| ArgumentException | *filePath* is `null` or `empty` |

### See Also {#see-also-3}

* class [VCardLoadOptions](../../vcardloadoptions/)
* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)
