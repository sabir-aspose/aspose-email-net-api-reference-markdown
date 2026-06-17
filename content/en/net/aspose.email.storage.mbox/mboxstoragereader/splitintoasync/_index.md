---
title: "MboxStorageReader.SplitIntoAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "MboxStorageReader method. Splits the mbox storage into less sized parts"
type: docs
url: "/net/aspose.email.storage.mbox/mboxstoragereader/splitintoasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.storage.mbox/mboxstoragereader/splitintoasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:44:34+00:00"
---
## SplitIntoAsync(long, string, string, CancellationToken) {#splitintoasync}

Splits the mbox storage into less sized parts.

```csharp
public Task SplitIntoAsync(long chunkSize, string outputPath, string partFileNamePrefix, 
    CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| chunkSize | Int64 | The approximate size of a chunk in bytes. |
| outputPath | String | The folder path where chunks will be created. |
| partFileNamePrefix | String |  |
| token | CancellationToken | A CancellationToken that enables the possible cancellation of the operation. |

### Return Value {#return-value}

The Task object

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| ArgumentException | Throws when the path parameter is null or empty. |

### See Also {#see-also}

* class [MboxStorageReader](../)
* namespace [Aspose.Email.Storage.Mbox](../../mboxstoragereader/)
* assembly [Aspose.Email](../../../)

---

## SplitIntoAsync(long, string, CancellationToken) {#splitintoasync_1}

Splits the mbox storage into less sized parts.

```csharp
public Task SplitIntoAsync(long chunkSize, string outputPath, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| chunkSize | Int64 | The approximate size of a chunk in bytes. |
| outputPath | String | The folder path where chunks will be created. |
| token | CancellationToken | A CancellationToken that enables the possible cancellation of the operation. |

### Return Value {#return-value-1}

The Task object

### Exceptions {#exceptions-1}

| exception | condition |
| --- | --- |
| ArgumentException | Throws when the path parameter is null or empty. |

### See Also {#see-also-1}

* class [MboxStorageReader](../)
* namespace [Aspose.Email.Storage.Mbox](../../mboxstoragereader/)
* assembly [Aspose.Email](../../../)
