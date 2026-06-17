---
title: "FolderInfo.AddMapiMessageItem"
second_title: "Aspose.Email for .NET API Reference"
description: "FolderInfo method. Adds the IMapiMessageItem object into folder"
type: docs
url: "/net/aspose.email.storage.pst/folderinfo/addmapimessageitem/"
source_url: "https://reference.aspose.com/email/net/aspose.email.storage.pst/folderinfo/addmapimessageitem/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:45:24+00:00"
---
## FolderInfo.AddMapiMessageItem method {#folderinfoaddmapimessageitem-method}

Adds the IMapiMessageItem object into folder.

```csharp
public string AddMapiMessageItem(IMapiMessageItem item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | IMapiMessageItem | The item necessary to add. |

### Return Value {#return-value}

The string that represents the EntryId of the added item.

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| NotImplementedException | throws, if a PST file version is ANSI. |
| ArgumentNullException | throws, if an item to add is null. |
| InvalidOperationException | throws, if a PST is open for reading only. |
| NotSupportedException | Thrown when MessageClass doesn’t belong to IPM.Note, IPM.StickyNote, IPM.Contact, IPM.Activity, IPM.Appointment, IPM.Schedule.meeting, IPM.Task. |
| InvalidOperationException | Thrown when MessageClass doesn’t correspond to the folder’s ContainerClass. |

### See Also {#see-also}

* interface [IMapiMessageItem](../../../aspose.email.mapi/imapimessageitem/)
* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)
