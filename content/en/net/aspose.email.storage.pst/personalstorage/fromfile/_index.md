---
title: "PersonalStorage.FromFile"
second_title: "Aspose.Email for .NET API Reference"
description: "PersonalStorage method. Load PST from file"
type: docs
url: "/net/aspose.email.storage.pst/personalstorage/fromfile/"
source_url: "https://reference.aspose.com/email/net/aspose.email.storage.pst/personalstorage/fromfile/"
generated_from: "online-reference"
fetched_at: "2026-06-17T08:24:36+00:00"
---
## FromFile(string) {#fromfile}

Load PST from file.

```csharp
public static PersonalStorage FromFile(string fileName)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fileName | String | Name of .pst file. |

### Return Value {#return-value}

A PersonalStorage object that represents the current PST.

## Remarks {#remarks}

By default, the pst will support writing.

### See Also {#see-also}

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## FromFile(string, bool) {#fromfile_2}

Load PST from file.

```csharp
public static PersonalStorage FromFile(string fileName, bool writable)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fileName | String | Name of .pst file. |
| writable | Boolean | if set to `true` then the the pst file will support writing, otherwise it will be opened in read-only mode. |

### Return Value {#return-value-1}

A PersonalStorage object that represents the current PST.

### See Also {#see-also-1}

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## FromFile(string, PersonalStorageLoadOptions) {#fromfile_1}

Load PST from file.

```csharp
public static PersonalStorage FromFile(string fileName, PersonalStorageLoadOptions loadOptions)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fileName | String | Name of .pst file. |
| loadOptions | PersonalStorageLoadOptions | The load options. |

### Return Value {#return-value-2}

A PersonalStorage object that represents the current PST.

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| ArgumentNullException | fileName - File name can not be null or empty |
| ArgumentException | PersonalStorageLoadOptions.LeaveStreamOpen can not be true. |

### See Also {#see-also-2}

* class [PersonalStorageLoadOptions](../../personalstorageloadoptions/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)
