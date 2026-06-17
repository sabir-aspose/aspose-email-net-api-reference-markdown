---
title: "MessageObject.Save"
second_title: "Aspose.Email for .NET API Reference"
description: "MessageObject method. Saves the current message object to the specified file"
type: docs
url: "/net/aspose.email.mapi.msg/messageobject/save/"
source_url: "https://reference.aspose.com/email/net/aspose.email.mapi.msg/messageobject/save/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:22:25+00:00"
---
## Save(string, MessageObjectSaveFormat) {#save_1}

Saves the current message object to the specified file.

```csharp
public void Save(string fileName, MessageObjectSaveFormat format)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fileName | String | Name of the file. |
| format | MessageObjectSaveFormat | The format of the output data. |

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| ArgumentOutOfRangeException | If *format* value is not valid. |

## Remarks {#remarks}

In addition same set of exceptions could be thrown as for the String) call.

### See Also {#see-also}

* enum [MessageObjectSaveFormat](../../messageobjectsaveformat/)
* class [MessageObject](../)
* namespace [Aspose.Email.Mapi.Msg](../../messageobject/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream, MessageObjectSaveFormat) {#save}

Saves the current message object to the specified stream.

```csharp
public void Save(Stream stream, MessageObjectSaveFormat format)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | Stream | The stream to write to. |
| format | MessageObjectSaveFormat | The format of the output data. |

### Exceptions {#exceptions-1}

| exception | condition |
| --- | --- |
| ArgumentNullException | If *stream* is null. |
| ArgumentOutOfRangeException | If *format* value is not valid. |

### See Also {#see-also-1}

* enum [MessageObjectSaveFormat](../../messageobjectsaveformat/)
* class [MessageObject](../)
* namespace [Aspose.Email.Mapi.Msg](../../messageobject/)
* assembly [Aspose.Email](../../../)
