---
title: "MapiJournal.GetUnderlyingMessage"
second_title: "Aspose.Email for .NET API Reference"
description: "MapiJournal method. Retrieves the underlying MapiMessage object"
type: docs
url: "/net/aspose.email.mapi/mapijournal/getunderlyingmessage/"
source_url: "https://reference.aspose.com/email/net/aspose.email.mapi/mapijournal/getunderlyingmessage/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:29:26+00:00"
---
## MapiJournal.GetUnderlyingMessage method {#mapijournalgetunderlyingmessage-method}

Retrieves the underlying MapiMessage object.

```csharp
public MapiMessage GetUnderlyingMessage()
```

### Return Value {#return-value}

The [`MapiMessage`](../../mapimessage/) object.

## Examples {#examples}

Retrieves the underlying MAPI message from a MapiJournal object and prints out its message class.

[C#]

```csharp
// Retrieve the underlying MAPI message from the MapiJournal object
MapiMessage msg = mapiJournal.GetUnderlyingMessage();
   
// Print out the message class of the MAPI message
// Will output "IPM.Activity"
Console.WriteLine(msg.MessageClass);
```

[Visual Basic]

```csharp
' Retrieve the underlying MAPI message from the MapiJournal object
Dim msg As MapiMessage = mapiJournal.GetUnderlyingMessage()

' Print out the message class of the MAPI message
' Will output "IPM.Activity"
Console.WriteLine(msg.MessageClass)
```

### See Also {#see-also}

* class [MapiMessage](../../mapimessage/)
* class [MapiJournal](../)
* namespace [Aspose.Email.Mapi](../../mapijournal/)
* assembly [Aspose.Email](../../../)
