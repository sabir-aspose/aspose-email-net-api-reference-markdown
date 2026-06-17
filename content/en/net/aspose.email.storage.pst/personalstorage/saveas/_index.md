---
title: "PersonalStorage.SaveAs"
second_title: "Aspose.Email for .NET API Reference"
description: "PersonalStorage method. Saves the current object to a specified file format in a different file"
type: docs
url: "/net/aspose.email.storage.pst/personalstorage/saveas/"
source_url: "https://reference.aspose.com/email/net/aspose.email.storage.pst/personalstorage/saveas/"
generated_from: "online-reference"
fetched_at: "2026-06-17T08:24:48+00:00"
---
## SaveAs(string, FileFormat) {#saveas_1}

Saves the current object to a specified file format in a different file.

```csharp
public void SaveAs(string fileName, FileFormat format)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fileName | String | The name of the file to be saved. |
| format | FileFormat | The [`FileFormat`](../../fileformat/) is to be used when saving a file. |

## Remarks {#remarks}

It is used for the fast OST to PST conversion. The method doesn’t support conversion of OST created by MS Office 2013 and later versions. To convert an OST of later version, create a new PST and use the [`MergeWith`](../mergewith/) method.

### See Also {#see-also}

* enum [FileFormat](../../fileformat/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## SaveAs(Stream, FileFormat) {#saveas}

Saves the current object to a specified file format in a stream.

```csharp
public void SaveAs(Stream stream, FileFormat format)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | Stream | The stream to be saved. |
| format | FileFormat | The [`FileFormat`](../../fileformat/) is to be used. |

## Remarks {#remarks-1}

It is used for the fast OST to PST conversion. The method doesn’t support conversion of OST created by MS Office 2013 and later versions. To convert an OST of later version, create a new PST and use the [`MergeWith`](../mergewith/) method.

### See Also {#see-also-1}

* enum [FileFormat](../../fileformat/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)
