---
title: "PersonalStorage.FromStream"
second_title: "Aspose.Email for .NET API Reference"
description: "PersonalStorage method. Load PST from stream"
type: docs
url: "/net/aspose.email.storage.pst/personalstorage/fromstream/"
source_url: "https://reference.aspose.com/email/net/aspose.email.storage.pst/personalstorage/fromstream/"
generated_from: "online-reference"
fetched_at: "2026-06-17T08:24:38+00:00"
---
## FromStream(Stream, bool) {#fromstream_2}

Load PST from stream.

```csharp
public static PersonalStorage FromStream(Stream stream, bool writable)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | Stream | The System.IO.Stream. |
| writable | Boolean | if set to `true` then the the pst will support writing, otherwise it will be opened in read-only mode. |

### Return Value {#return-value}

A PersonalStorage object that represents the current PST.

### See Also {#see-also}

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## FromStream(Stream, PersonalStorageLoadOptions) {#fromstream_1}

Load PST from stream.

```csharp
public static PersonalStorage FromStream(Stream stream, PersonalStorageLoadOptions loadOptions)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | Stream | The System.IO.Stream. |
| loadOptions | PersonalStorageLoadOptions | The load options. |

### Return Value {#return-value-1}

A PersonalStorage object that represents the current PST.

### See Also {#see-also-1}

* class [PersonalStorageLoadOptions](../../personalstorageloadoptions/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## FromStream(Stream) {#fromstream}

Load PST from stream.

```csharp
public static PersonalStorage FromStream(Stream stream)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | Stream | The System.IO.Stream. |

### Return Value {#return-value-2}

A PersonalStorage object that represents the current PST.

## Remarks {#remarks}

By default, the pst will support writing.

### See Also {#see-also-2}

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)
