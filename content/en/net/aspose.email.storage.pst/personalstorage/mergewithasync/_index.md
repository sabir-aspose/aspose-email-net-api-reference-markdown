---
title: "PersonalStorage.MergeWithAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "PersonalStorage method. Merges the pst storage with one or more other pst files. Thus the combined files are sources"
type: docs
url: "/net/aspose.email.storage.pst/personalstorage/mergewithasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.storage.pst/personalstorage/mergewithasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T08:24:45+00:00"
---
## MergeWithAsync(string[], CancellationToken) {#mergewithasync_1}

Merges the pst storage with one or more other pst files. Thus, the combined files are sources.

```csharp
public Task MergeWithAsync(string[] sourceFileNames, CancellationToken token = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| sourceFileNames | String[] | The source file names. |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| ArgumentNullException | “Throws when the filename collection is null.” |
| ArgumentException | “Throws when the filename in collection is null or empty.” |

### See Also {#see-also}

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## MergeWithAsync(Stream[], CancellationToken) {#mergewithasync}

Merges the pst storage with one or more other pst streams. Thus, the combined stream are sources.

```csharp
public Task MergeWithAsync(Stream[] sourceStreams, CancellationToken token = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| sourceStreams | Stream[] | The source streams. |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Exceptions {#exceptions-1}

| exception | condition |
| --- | --- |
| ArgumentNullException | “Throws when the stream collection is null.” |
| ArgumentException | “Throws when the stream in collection is null.” |

### See Also {#see-also-1}

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)
