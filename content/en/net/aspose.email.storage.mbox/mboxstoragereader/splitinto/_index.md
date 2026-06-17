---
title: "MboxStorageReader.SplitInto"
second_title: "Aspose.Email for .NET API Reference"
description: "MboxStorageReader method. Splits the mbox storage into less sized parts"
type: docs
url: "/net/aspose.email.storage.mbox/mboxstoragereader/splitinto/"
source_url: "https://reference.aspose.com/email/net/aspose.email.storage.mbox/mboxstoragereader/splitinto/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:44:33+00:00"
---
## SplitInto(long, string) {#splitinto_2}

Splits the mbox storage into less sized parts.

```csharp
public void SplitInto(long chunkSize, string outputPath)
```

| Parameter | Type | Description |
| --- | --- | --- |
| chunkSize | Int64 | The approximate size of a chunk in bytes. |
| outputPath | String | The folder path where chunks will be created. |

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| ArgumentException | Throws when the path parameter is null or empty. |

### See Also {#see-also}

* class [MboxStorageReader](../)
* namespace [Aspose.Email.Storage.Mbox](../../mboxstoragereader/)
* assembly [Aspose.Email](../../../)

---

## SplitInto(long, string, string) {#splitinto_3}

```csharp
public void SplitInto(long chunkSize, string outputPath, string partFileNamePrefix)
```

### See Also {#see-also-1}

* class [MboxStorageReader](../)
* namespace [Aspose.Email.Storage.Mbox](../../mboxstoragereader/)
* assembly [Aspose.Email](../../../)
