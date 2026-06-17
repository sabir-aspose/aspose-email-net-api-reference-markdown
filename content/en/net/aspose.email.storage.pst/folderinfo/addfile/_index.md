---
title: "FolderInfo.AddFile"
second_title: "Aspose.Email for .NET API Reference"
description: "FolderInfo method. Adds a file into pst folder"
type: docs
url: "/net/aspose.email.storage.pst/folderinfo/addfile/"
source_url: "https://reference.aspose.com/email/net/aspose.email.storage.pst/folderinfo/addfile/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:45:23+00:00"
---
## FolderInfo.AddFile method {#folderinfoaddfile-method}

Adds a file into pst folder.

```csharp
public string AddFile(string fileName, string messageClass)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fileName | String | The name of file necessary to add. |
| messageClass | String | The message class. |

### Return Value {#return-value}

The string that represents the EntryId of the added message.

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| NotImplementedException | throws, if a PST file version is ANSI. |
| ArgumentNullException | throws, if a name of file to add is null or empty. |
| InvalidOperationException | throws, if a PST is open for reading only. |

### See Also {#see-also}

* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)
