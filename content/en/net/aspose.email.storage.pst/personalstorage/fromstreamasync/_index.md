---
title: "PersonalStorage.FromStreamAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "PersonalStorage method. Load PST from file"
type: docs
url: "/net/aspose.email.storage.pst/personalstorage/fromstreamasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.storage.pst/personalstorage/fromstreamasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T08:24:38+00:00"
---
## FromStreamAsync(Stream, CancellationToken) {#fromstreamasync_2}

Load PST from file.

```csharp
public static Task<PersonalStorage> FromStreamAsync(Stream stream, 
    CancellationToken token = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | Stream | The System.IO.Stream. |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value}

A PersonalStorage object that represents the current PST.

## Remarks {#remarks}

By default, the pst will support writing.

### See Also {#see-also}

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## FromStreamAsync(Stream, bool, CancellationToken) {#fromstreamasync_1}

```csharp
public static Task<PersonalStorage> FromStreamAsync(Stream stream, bool writable, 
    CancellationToken token = default)
```

### See Also {#see-also-1}

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## FromStreamAsync(Stream, PersonalStorageLoadOptions, CancellationToken) {#fromstreamasync}

Load PST from file.

```csharp
public static Task<PersonalStorage> FromStreamAsync(Stream stream, 
    PersonalStorageLoadOptions loadOptions, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | Stream | The System.IO.Stream. |
| loadOptions | PersonalStorageLoadOptions | The load options. |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-1}

A PersonalStorage object that represents the current PST.

## Remarks {#remarks-1}

By default, the pst will support writing.

### See Also {#see-also-2}

* class [PersonalStorageLoadOptions](../../personalstorageloadoptions/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)
