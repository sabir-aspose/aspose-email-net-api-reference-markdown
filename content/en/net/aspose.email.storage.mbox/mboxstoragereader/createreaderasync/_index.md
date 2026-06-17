---
title: "MboxStorageReader.CreateReaderAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "MboxStorageReader method. Creates the instance of reader"
type: docs
url: "/net/aspose.email.storage.mbox/mboxstoragereader/createreaderasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.storage.mbox/mboxstoragereader/createreaderasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:44:23+00:00"
---
## CreateReaderAsync(string, MboxLoadOptions, CancellationToken) {#createreaderasync_1}

Creates the instance of reader.

```csharp
public static Task<MboxStorageReader> CreateReaderAsync(string fileName, MboxLoadOptions options, 
    CancellationToken token = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fileName | String | The full name of the file. |
| options | MboxLoadOptions | additional options when loading a Mbox storage[`MboxLoadOptions`](../../mboxloadoptions/). |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| ArgumentNullException |  |

### See Also {#see-also}

* class [MboxLoadOptions](../../mboxloadoptions/)
* class [MboxStorageReader](../)
* namespace [Aspose.Email.Storage.Mbox](../../mboxstoragereader/)
* assembly [Aspose.Email](../../../)

---

## CreateReaderAsync(Stream, MboxLoadOptions, CancellationToken) {#createreaderasync}

Creates the instance of reader.

```csharp
public static Task<MboxStorageReader> CreateReaderAsync(Stream stream, MboxLoadOptions options, 
    CancellationToken token = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | Stream | The stream. |
| options | MboxLoadOptions | additional options when loading a Mbox storage[`MboxLoadOptions`](../../mboxloadoptions/). |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value}

A read [`MboxStorageReader`](../)

### Exceptions {#exceptions-1}

| exception | condition |
| --- | --- |
| ArgumentNullException |  |

### See Also {#see-also-1}

* class [MboxLoadOptions](../../mboxloadoptions/)
* class [MboxStorageReader](../)
* namespace [Aspose.Email.Storage.Mbox](../../mboxstoragereader/)
* assembly [Aspose.Email](../../../)
