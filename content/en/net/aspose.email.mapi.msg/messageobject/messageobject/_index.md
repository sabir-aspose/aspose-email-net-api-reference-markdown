---
title: "MessageObject.MessageObject"
second_title: "Aspose.Email for .NET API Reference"
description: "MessageObject constructor. Initializes a new instance of the MessageObject class"
type: docs
url: "/net/aspose.email.mapi.msg/messageobject/messageobject/"
source_url: "https://reference.aspose.com/email/net/aspose.email.mapi.msg/messageobject/messageobject/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:22:22+00:00"
---
## MessageObject(Stream, MessageObjectLoadFormat) {#constructor}

Initializes a new instance of the [`MessageObject`](../) class.

```csharp
public MessageObject(Stream stream, MessageObjectLoadFormat loadFormat)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | Stream | The stream to initialize this object from. |
| loadFormat | MessageObjectLoadFormat | The source format message object is stored with. |

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| ArgumentNullException | If given stream is null. |
| ArgumentOutOfRangeException | If specified *loadFormat* is not supported. |

### See Also {#see-also}

* enum [MessageObjectLoadFormat](../../messageobjectloadformat/)
* class [MessageObject](../)
* namespace [Aspose.Email.Mapi.Msg](../../messageobject/)
* assembly [Aspose.Email](../../../)

---

## MessageObject(string, MessageObjectLoadFormat) {#constructor_1}

Initializes a new instance of the [`MessageObject`](../) class.

```csharp
public MessageObject(string fileName, MessageObjectLoadFormat loadFormat)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fileName | String | Name of the file to read from. |
| loadFormat | MessageObjectLoadFormat | The source format message object is stored with. |

### Exceptions {#exceptions-1}

| exception | condition |
| --- | --- |
| ArgumentOutOfRangeException | If specified *loadFormat* is not supported. |

## Remarks {#remarks}

In addition same set of exceptions could be thrown as for the FileMode) call.

### See Also {#see-also-1}

* enum [MessageObjectLoadFormat](../../messageobjectloadformat/)
* class [MessageObject](../)
* namespace [Aspose.Email.Mapi.Msg](../../messageobject/)
* assembly [Aspose.Email](../../../)
