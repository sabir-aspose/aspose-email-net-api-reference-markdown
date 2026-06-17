---
title: "FolderInfo.DeleteChildItem"
second_title: "Aspose.Email for .NET API Reference"
description: "FolderInfo method. Deletes the item folder or message by its entryId"
type: docs
url: "/net/aspose.email.storage.pst/folderinfo/deletechilditem/"
source_url: "https://reference.aspose.com/email/net/aspose.email.storage.pst/folderinfo/deletechilditem/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:45:39+00:00"
---
## FolderInfo.DeleteChildItem method {#folderinfodeletechilditem-method}

Deletes the item (folder or message) by it’s entryId.

```csharp
public void DeleteChildItem(byte[] entryId)
```

| Parameter | Type | Description |
| --- | --- | --- |
| entryId | Byte[] | The entry id. |

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| ArgumentNullException | throws, if entryId is null. |
| InvalidOperationException | throws, if the item doesn’t belong to the folder or the item can’t be deleted or entryID has the incorrect value. |
| InvalidOperationException | throws, if a PST is open for reading only. |
| NotImplementedException | Thrown when attempting to edit the ANSI file version. |

## Remarks {#remarks}

The item must be contained in a folder.

### See Also {#see-also}

* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)
