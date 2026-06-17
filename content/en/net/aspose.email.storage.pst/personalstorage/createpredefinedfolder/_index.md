---
title: "PersonalStorage.CreatePredefinedFolder"
second_title: "Aspose.Email for .NET API Reference"
description: "PersonalStorage method. Creates the standard interpersonal message IPM folder"
type: docs
url: "/net/aspose.email.storage.pst/personalstorage/createpredefinedfolder/"
source_url: "https://reference.aspose.com/email/net/aspose.email.storage.pst/personalstorage/createpredefinedfolder/"
generated_from: "online-reference"
fetched_at: "2026-06-17T08:24:26+00:00"
---
## CreatePredefinedFolder(string, StandardIpmFolder, bool) {#createpredefinedfolder_1}

Creates the standard interpersonal message (IPM) folder.

```csharp
public FolderInfo CreatePredefinedFolder(string name, StandardIpmFolder defaultFolder, 
    bool createHierarchy)
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | String | The name of folder. |
| defaultFolder | StandardIpmFolder | The value of [`StandardIpmFolder`](../../standardipmfolder/) enumeration. |
| createHierarchy | Boolean | if set to `true`, it is possible to create a folder hierarchy using string notation. Backslash (’') is used as path separator. |

### Return Value {#return-value}

A [`FolderInfo`](../../folderinfo/) object that represents a standard IPM folder.

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| NotImplementedException | throws, if a PST file version is ANSI. |

### See Also {#see-also}

* class [FolderInfo](../../folderinfo/)
* enum [StandardIpmFolder](../../standardipmfolder/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## CreatePredefinedFolder(string, StandardIpmFolder) {#createpredefinedfolder}

Creates the standard interpersonal message (IPM) folder.

```csharp
public FolderInfo CreatePredefinedFolder(string name, StandardIpmFolder defaultFolder)
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | String | The name of folder. |
| defaultFolder | StandardIpmFolder | The value of [`StandardIpmFolder`](../../standardipmfolder/) enumeration. |

### Return Value {#return-value-1}

A [`FolderInfo`](../../folderinfo/) object that represents a standard IPM folder.

### Exceptions {#exceptions-1}

| exception | condition |
| --- | --- |
| InvalidOperationException | Thrown when attempting to modify a PST file that is open for reading only. |
| NotImplementedException | Thrown when attempting to edit the ANSI file version. |
| InvalidOperationException | Thrown when standard folder already exists. |
| NotImplementedException | Thrown when attempting to edit the OST file format. |

### See Also {#see-also-1}

* class [FolderInfo](../../folderinfo/)
* enum [StandardIpmFolder](../../standardipmfolder/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)
