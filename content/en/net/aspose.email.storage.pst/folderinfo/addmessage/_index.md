---
title: "FolderInfo.AddMessage"
second_title: "Aspose.Email for .NET API Reference"
description: "FolderInfo method. Adds a new message into folder"
type: docs
url: "/net/aspose.email.storage.pst/folderinfo/addmessage/"
source_url: "https://reference.aspose.com/email/net/aspose.email.storage.pst/folderinfo/addmessage/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:45:26+00:00"
---
## FolderInfo.AddMessage method {#folderinfoaddmessage-method}

Adds a new message into folder.

```csharp
public string AddMessage(MapiMessage message)
```

| Parameter | Type | Description |
| --- | --- | --- |
| message | MapiMessage | The message necessary to add. |

### Return Value {#return-value}

The string that represents the EntryId of the added message.

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| NotImplementedException | throws, if a PST file version is ANSI. |
| ArgumentNullException | throws, if a message to add is null. |
| InvalidOperationException | throws, if a PST is open for reading only. |

### See Also {#see-also}

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)
