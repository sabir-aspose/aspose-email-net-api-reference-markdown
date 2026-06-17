---
title: "MapiNote.Save"
second_title: "Aspose.Email for .NET API Reference"
description: "MapiNote method. Saves this MapiNote to the given stream using specified format"
type: docs
url: "/net/aspose.email.mapi/mapinote/save/"
source_url: "https://reference.aspose.com/email/net/aspose.email.mapi/mapinote/save/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:31:28+00:00"
---
## Save(Stream, NoteSaveFormat) {#save}

Saves this [`MapiNote`](../) to the given stream using specified format.

```csharp
public void Save(Stream stream, NoteSaveFormat saveFormat)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | Stream | A stream to save to. |
| saveFormat | NoteSaveFormat | A save format. |

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| ArgumentNullException | *stream* is `null`. |
| NotSupportedException | *stream* does not support writing. |
| NotSupportedException | The specified format is not supported. |

### See Also {#see-also}

* enum [NoteSaveFormat](../../notesaveformat/)
* class [MapiNote](../)
* namespace [Aspose.Email.Mapi](../../mapinote/)
* assembly [Aspose.Email](../../../)

---

## Save(string, NoteSaveFormat) {#save_1}

Saves this [`MapiNote`](../) into file using specified format.

```csharp
public void Save(string filePath, NoteSaveFormat saveFormat)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String | A file name. |
| saveFormat | NoteSaveFormat | A save format. |

### Exceptions {#exceptions-1}

| exception | condition |
| --- | --- |
| ArgumentException | *filePath* is `null` or `empty`. |
| NotSupportedException | some save option is not supported |

### See Also {#see-also-1}

* enum [NoteSaveFormat](../../notesaveformat/)
* class [MapiNote](../)
* namespace [Aspose.Email.Mapi](../../mapinote/)
* assembly [Aspose.Email](../../../)
