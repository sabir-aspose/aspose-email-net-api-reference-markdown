---
title: "MapiNote.GetUnderlyingMessage"
second_title: "Aspose.Email for .NET API Reference"
description: "MapiNote method. Retrieves the underlying MapiMessage object"
type: docs
url: "/net/aspose.email.mapi/mapinote/getunderlyingmessage/"
source_url: "https://reference.aspose.com/email/net/aspose.email.mapi/mapinote/getunderlyingmessage/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:31:13+00:00"
---
## MapiNote.GetUnderlyingMessage method {#mapinotegetunderlyingmessage-method}

Retrieves the underlying MapiMessage object.

```csharp
public MapiMessage GetUnderlyingMessage()
```

### Return Value {#return-value}

The [`MapiMessage`](../../mapimessage/) object.

## Examples {#examples}

Retrieves the underlying MAPI message from a MapiNote object and prints out its message class.

[C#]

```csharp
// Retrieve the underlying MAPI message from the MapiNote object
MapiMessage msg = mapiNote.GetUnderlyingMessage();
   
// Print out the message class of the MAPI message
// Will output "IPM.StickyNote"
Console.WriteLine(msg.MessageClass);
```

[Visual Basic]

```csharp
' Retrieve the underlying MAPI message from the MapiNote object
Dim msg As MapiMessage = mapiNote.GetUnderlyingMessage()

' Print out the message class of the MAPI message
' Will output "IPM.StickyNote"
Console.WriteLine(msg.MessageClass)
```

### See Also {#see-also}

* class [MapiMessage](../../mapimessage/)
* class [MapiNote](../)
* namespace [Aspose.Email.Mapi](../../mapinote/)
* assembly [Aspose.Email](../../../)
