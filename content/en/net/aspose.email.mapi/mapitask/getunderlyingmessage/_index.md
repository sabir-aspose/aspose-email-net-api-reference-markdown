---
title: "MapiTask.GetUnderlyingMessage"
second_title: "Aspose.Email for .NET API Reference"
description: "MapiTask method. Retrieves the underlying MapiMessage object"
type: docs
url: "/net/aspose.email.mapi/mapitask/getunderlyingmessage/"
source_url: "https://reference.aspose.com/email/net/aspose.email.mapi/mapitask/getunderlyingmessage/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:32:59+00:00"
---
## MapiTask.GetUnderlyingMessage method {#mapitaskgetunderlyingmessage-method}

Retrieves the underlying MapiMessage object.

```csharp
public MapiMessage GetUnderlyingMessage()
```

### Return Value {#return-value}

The [`MapiMessage`](../../mapimessage/) object.

## Examples {#examples}

Retrieves the underlying MAPI message from a MapiTask object and prints out its message class.

[C#]

```csharp
// Retrieve the underlying MAPI message from the MapiTask object
MapiMessage msg = mapiTask.GetUnderlyingMessage();
   
// Print out the message class of the MAPI message
// Will output "IPM.Task"
Console.WriteLine(msg.MessageClass);
```

[Visual Basic]

```csharp
' Retrieve the underlying MAPI message from the MapiTask object
Dim msg As MapiMessage = mapiTask.GetUnderlyingMessage()

' Print out the message class of the MAPI message
' Will output "IPM.Task"
Console.WriteLine(msg.MessageClass)
```

### See Also {#see-also}

* class [MapiMessage](../../mapimessage/)
* class [MapiTask](../)
* namespace [Aspose.Email.Mapi](../../mapitask/)
* assembly [Aspose.Email](../../../)
