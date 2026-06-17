---
title: "FolderInfo.ChangeMessages"
second_title: "Aspose.Email for .NET API Reference"
description: "FolderInfo method. Changes the messages in folder"
type: docs
url: "/net/aspose.email.storage.pst/folderinfo/changemessages/"
source_url: "https://reference.aspose.com/email/net/aspose.email.storage.pst/folderinfo/changemessages/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:45:32+00:00"
---
## ChangeMessages(IEnumerable<string>, MapiPropertyCollection) {#changemessages_1}

Changes the messages in folder.

```csharp
public void ChangeMessages(IEnumerable<string> entryIdCollection, 
    MapiPropertyCollection updatedProperties)
```

| Parameter | Type | Description |
| --- | --- | --- |
| entryIdCollection | IEnumerable`1 | The entry identifier collection. |
| updatedProperties | MapiPropertyCollection | The updated properties. |

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| NotImplementedException | The ANSI file version editing is not implemented. |
| InvalidOperationException | The PST is open for reading only. or The entryId is incorrect. |
| ArgumentNullException | entryIdCollection;The collection of entry ids cannot be null. or updatedProperties;The collection of properties cannot be null. |

### See Also {#see-also}

* class [MapiPropertyCollection](../../../aspose.email.mapi/mapipropertycollection/)
* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessages(MapiPropertyCollection) {#changemessages}

Changes all messages in folder.

```csharp
public void ChangeMessages(MapiPropertyCollection updatedProperties)
```

| Parameter | Type | Description |
| --- | --- | --- |
| updatedProperties | MapiPropertyCollection | The updated properties. |

### Exceptions {#exceptions-1}

| exception | condition |
| --- | --- |
| NotImplementedException | The ANSI file version editing is not implemented. |
| InvalidOperationException | The PST is open for reading only. or The entryId is incorrect. |
| ArgumentNullException | entryIdCollection;The collection of entry ids cannot be null. or updatedProperties;The collection of properties cannot be null. |

### See Also {#see-also-1}

* class [MapiPropertyCollection](../../../aspose.email.mapi/mapipropertycollection/)
* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)
