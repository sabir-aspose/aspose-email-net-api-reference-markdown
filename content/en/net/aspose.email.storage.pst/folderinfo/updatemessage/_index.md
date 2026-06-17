---
title: "FolderInfo.UpdateMessage"
second_title: "Aspose.Email for .NET API Reference"
description: "FolderInfo method. Updates the message in folder"
type: docs
url: "/net/aspose.email.storage.pst/folderinfo/updatemessage/"
source_url: "https://reference.aspose.com/email/net/aspose.email.storage.pst/folderinfo/updatemessage/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:46:02+00:00"
---
## FolderInfo.UpdateMessage method {#folderinfoupdatemessage-method}

Updates the message in folder.

```csharp
public void UpdateMessage(string entryId, MapiMessageItemBase updatedMessage)
```

| Parameter | Type | Description |
| --- | --- | --- |
| entryId | String | The message entry identifier. |
| updatedMessage | MapiMessageItemBase | The updated message. |

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| NotImplementedException | The ANSI file version editing is not implemented. |
| InvalidOperationException | The PST is open for reading only. or The entryId is incorrect. |
| ArgumentNullException | entryId; The entry id cannot be null or empty. or updatedMessage; The message cannot be null. |

### See Also {#see-also}

* class [MapiMessageItemBase](../../../aspose.email.mapi/mapimessageitembase/)
* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)
