---
title: "PersonalStorage.SplitIntoAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "PersonalStorage method. Splits the pst storage into less sized parts"
type: docs
url: "/net/aspose.email.storage.pst/personalstorage/splitintoasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.storage.pst/personalstorage/splitintoasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T08:24:50+00:00"
---
## SplitIntoAsync(long, string, CancellationToken) {#splitintoasync_1}

Splits the pst storage into less sized parts.

```csharp
public Task SplitIntoAsync(long chunkSize, string path, CancellationToken token = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| chunkSize | Int64 | The approximate size of a chunk in bytes. |
| path | String | The folder path where chunks will be created. |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| ArgumentException | Throws when the path parameter is null or empty. |
| ArgumentException | Throws when the chunk size is less then the minimum size of pst file. |

### See Also {#see-also}

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## SplitIntoAsync(long, string, string, CancellationToken) {#splitintoasync}

Splits the pst storage into less sized parts.

```csharp
public Task SplitIntoAsync(long chunkSize, string partFileNamePrefix, string path, 
    CancellationToken token = default)
```

| Parameter | Description |
| --- | --- |
| chunkSize | The approximate size of a chunk in bytes. |
| partFileNamePrefix | The prefix to be added to the filename of each part of pst. The folder path where chunks will be created.Propagates notification that operations should be canceled. If provided, the prefix will be added to the beginning of each file name. If not provided (null or empty), the pst parts will be created without a prefix. |

### Exceptions {#exceptions-1}

| exception | condition |
| --- | --- |
| ArgumentException | Throws when the path parameter is null or empty. |
| ArgumentException | Throws when the chunk size is less then the minimum size of pst file. |

## Remarks {#remarks}

The pst file names are produced using the following template: {prefix}_part{number}.pst - {prefix}: The filename prefix provided by the partFileNamePrefix parameter. If not provided, this part will be omitted. - {number}: The number of the chunk file.

### See Also {#see-also-1}

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## SplitIntoAsync(IList<MailQuery>, string, CancellationToken) {#splitintoasync_3}

Splits the pst storage based on criteria.

```csharp
public Task SplitIntoAsync(IList<MailQuery> criteria, string path, 
    CancellationToken token = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| criteria | IList`1 | The collection of [`MailQuery`](../../../aspose.email.tools.search/mailquery/) that represents criteria of pst splitting. |
| path | String | The folder path where chunks will be created. |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Exceptions {#exceptions-2}

| exception | condition |
| --- | --- |
| ArgumentException | Throws when the path parameter is null or empty. |

### See Also {#see-also-2}

* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## SplitIntoAsync(IList<MailQuery>, string, string, CancellationToken) {#splitintoasync_2}

Splits the pst storage based on criteria.

```csharp
public Task SplitIntoAsync(IList<MailQuery> criteria, string partFileNamePrefix, string path, 
    CancellationToken token = default)
```

| Parameter | Description |
| --- | --- |
| criteria | The collection of [`MailQuery`](../../../aspose.email.tools.search/mailquery/) that represents criteria of pst splitting. |
| partFileNamePrefix | The prefix to be added to the filename of each part of pst. The folder path where chunks will be created.Propagates notification that operations should be canceled. If provided, the prefix will be added to the beginning of each file name. If not provided (null or empty), the pst parts will be created without a prefix. |

### Exceptions {#exceptions-3}

| exception | condition |
| --- | --- |
| ArgumentException | Throws when the path parameter is null or empty. |

## Remarks {#remarks-1}

The pst file names are produced using the following template: {prefix}_part{number}.pst - {prefix}: The filename prefix provided by the partFileNamePrefix parameter. If not provided, this part will be omitted. - {number}: The number of the chunk file.

### See Also {#see-also-3}

* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)
