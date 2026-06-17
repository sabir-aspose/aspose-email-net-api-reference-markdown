---
title: "PersonalStorage.FromFileAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "PersonalStorage method. Load PST from file"
type: docs
url: "/net/aspose.email.storage.pst/personalstorage/fromfileasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.storage.pst/personalstorage/fromfileasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T08:24:37+00:00"
---
## FromFileAsync(string, CancellationToken) {#fromfileasync_2}

Load PST from file.

```csharp
public static Task<PersonalStorage> FromFileAsync(string fileName, 
    CancellationToken token = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fileName | String | Name of .pst file. |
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

## FromFileAsync(string, bool, CancellationToken) {#fromfileasync_1}

```csharp
public static Task<PersonalStorage> FromFileAsync(string fileName, bool writable, 
    CancellationToken token = default)
```

### See Also {#see-also-1}

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## FromFileAsync(string, PersonalStorageLoadOptions, CancellationToken) {#fromfileasync}

Load PST from file.

```csharp
public static Task<PersonalStorage> FromFileAsync(string fileName, 
    PersonalStorageLoadOptions loadOptions, CancellationToken token = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fileName | String | Name of .pst file. |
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
