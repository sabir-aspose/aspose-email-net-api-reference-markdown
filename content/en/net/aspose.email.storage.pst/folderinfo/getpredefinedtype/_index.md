---
title: "FolderInfo.GetPredefinedType"
second_title: "Aspose.Email for .NET API Reference"
description: "FolderInfo method. Gets the type of predefined folder"
type: docs
url: "/net/aspose.email.storage.pst/folderinfo/getpredefinedtype/"
source_url: "https://reference.aspose.com/email/net/aspose.email.storage.pst/folderinfo/getpredefinedtype/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:45:50+00:00"
---
## FolderInfo.GetPredefinedType method {#folderinfogetpredefinedtype-method}

Gets the type of predefined folder.

```csharp
public StandardIpmFolder GetPredefinedType(bool getForTopLevelParent)
```

| Parameter | Type | Description |
| --- | --- | --- |
| getForTopLevelParent | Boolean | If true, returns the predefined type for the top-level parent folder. This determines whether the current folder is a subfolder of a predefined folder. If false, it returns the predefined type for the current folder. |

### Return Value {#return-value}

The [`StandardIpmFolder`](../../standardipmfolder/) enum value. If the folder is not predefined, it returns Unspecified

## Remarks {#remarks}

Checks if the folder is predefined by returning the corresponding type.

### See Also {#see-also}

* enum [StandardIpmFolder](../../standardipmfolder/)
* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)
