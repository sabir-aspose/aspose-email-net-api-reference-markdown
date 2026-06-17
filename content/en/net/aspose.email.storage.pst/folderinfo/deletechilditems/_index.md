---
title: "FolderInfo.DeleteChildItems"
second_title: "Aspose.Email for .NET API Reference"
description: "FolderInfo method. Deletes the child messages"
type: docs
url: "/net/aspose.email.storage.pst/folderinfo/deletechilditems/"
source_url: "https://reference.aspose.com/email/net/aspose.email.storage.pst/folderinfo/deletechilditems/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:45:40+00:00"
---
## FolderInfo.DeleteChildItems method {#folderinfodeletechilditems-method}

Deletes the child messages.

```csharp
public void DeleteChildItems(IEnumerable<string> entryIdCollection)
```

| Parameter | Type | Description |
| --- | --- | --- |
| entryIdCollection | IEnumerable`1 | The entry id collection. |

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| InvalidOperationException | The PST is open for reading only. or The item, to be deleted, doesn’t belong to this folder. or The search folder cannot be deleted. or The \Deleted Items\ folder cannot be deleted. or The entryId is incorrect. |
| ArgumentNullException | entryId;The entryId cannot be null. |
| NotImplementedException | Thrown when attempting to edit the ANSI file version. |

### See Also {#see-also}

* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)
