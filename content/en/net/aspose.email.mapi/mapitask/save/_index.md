---
title: "MapiTask.Save"
second_title: "Aspose.Email for .NET API Reference"
description: "MapiTask method. Saves this MapiTask to the given stream using specified format"
type: docs
url: "/net/aspose.email.mapi/mapitask/save/"
source_url: "https://reference.aspose.com/email/net/aspose.email.mapi/mapitask/save/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:33:08+00:00"
---
## Save(Stream, TaskSaveFormat) {#save}

Saves this [`MapiTask`](../) to the given stream using specified format.

```csharp
public void Save(Stream stream, TaskSaveFormat saveFormat)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | Stream | A stream to save to. |
| saveFormat | TaskSaveFormat | A save format. |

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| ArgumentNullException | *stream* is `null`. |
| NotSupportedException | *stream* does not support writing. |
| NotSupportedException | The specified format is not supported. |

### See Also {#see-also}

* enum [TaskSaveFormat](../../tasksaveformat/)
* class [MapiTask](../)
* namespace [Aspose.Email.Mapi](../../mapitask/)
* assembly [Aspose.Email](../../../)

---

## Save(string, TaskSaveFormat) {#save_1}

Saves this [`MapiTask`](../) into file using specified format.

```csharp
public void Save(string filePath, TaskSaveFormat saveFormat)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String | A file name. |
| saveFormat | TaskSaveFormat | A save format. |

### Exceptions {#exceptions-1}

| exception | condition |
| --- | --- |
| ArgumentException | *filePath* is `null` or `empty`. |
| NotSupportedException | some save option is not supported |

### See Also {#see-also-1}

* enum [TaskSaveFormat](../../tasksaveformat/)
* class [MapiTask](../)
* namespace [Aspose.Email.Mapi](../../mapitask/)
* assembly [Aspose.Email](../../../)
