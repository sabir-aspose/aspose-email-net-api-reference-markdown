---
title: "VCardContact.LoadAsMultiple"
second_title: "Aspose.Email for .NET API Reference"
description: "VCardContact method. Loads list of contacts from multi contact stream"
type: docs
url: "/net/aspose.email.personalinfo.vcard/vcardcontact/loadasmultiple/"
source_url: "https://reference.aspose.com/email/net/aspose.email.personalinfo.vcard/vcardcontact/loadasmultiple/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:35:31+00:00"
---
## LoadAsMultiple(Stream) {#loadasmultiple}

Loads list of contacts from multi contact stream.

```csharp
public static List<VCardContact> LoadAsMultiple(Stream stream)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | Stream | Source stream |

### Return Value {#return-value}

List of contacs

### See Also {#see-also}

* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)

---

## LoadAsMultiple(Stream, VCardLoadOptions) {#loadasmultiple_1}

Loads list of contacts from multi contact stream.

```csharp
public static List<VCardContact> LoadAsMultiple(Stream stream, VCardLoadOptions options)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | Stream | Source stream |
| options | VCardLoadOptions | Additional options when loading a VCardContact |

### Return Value {#return-value-1}

List of contacts

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| ArgumentNullException | Throws if stream is null |
| NotSupportedException | Throws if the stream is not readable |

### See Also {#see-also-1}

* class [VCardLoadOptions](../../vcardloadoptions/)
* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)

---

## LoadAsMultiple(string) {#loadasmultiple_3}

Loads list of contacts from multi contact file.

```csharp
public static List<VCardContact> LoadAsMultiple(string filePath)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String | Source file |

### Return Value {#return-value-2}

List of contacts

### See Also {#see-also-2}

* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)

---

## LoadAsMultiple(string, VCardLoadOptions) {#loadasmultiple_4}

```csharp
public static List<VCardContact> LoadAsMultiple(string filePath, VCardLoadOptions options)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String | Source file |
| options | VCardLoadOptions | Additional options when loading a VCardContact |

### Return Value {#return-value-3}

List of contacts

### Exceptions {#exceptions-1}

| exception | condition |
| --- | --- |
| ArgumentException | Throws if filePath is null or empty |

### See Also {#see-also-3}

* class [VCardLoadOptions](../../vcardloadoptions/)
* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)
