---
title: "MapiContact.GetUnderlyingMessage"
second_title: "Aspose.Email for .NET API Reference"
description: "MapiContact method. Retrieves the underlying MapiMessage object"
type: docs
url: "/net/aspose.email.mapi/mapicontact/getunderlyingmessage/"
source_url: "https://reference.aspose.com/email/net/aspose.email.mapi/mapicontact/getunderlyingmessage/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:26:38+00:00"
---
## MapiContact.GetUnderlyingMessage method {#mapicontactgetunderlyingmessage-method}

Retrieves the underlying MapiMessage object.

```csharp
public MapiMessage GetUnderlyingMessage()
```

### Return Value {#return-value}

The [`MapiMessage`](../../mapimessage/) object.

## Examples {#examples}

Retrieves the underlying MAPI message from a MapiContact object and prints out its message class.

[C#]

```csharp
// Retrieve the underlying MAPI message from the MapiContact object
MapiMessage msg = mapiContact.GetUnderlyingMessage();
   
// Print out the message class of the MAPI message
// Will output "IPM.Contact"
Console.WriteLine(msg.MessageClass);
```

[Visual Basic]

```csharp
' Retrieve the underlying MAPI message from the MapiContact object
Dim msg As MapiMessage = mapiContact.GetUnderlyingMessage()

' Print out the message class of the MAPI message
' Will output "IPM.Contact"
Console.WriteLine(msg.MessageClass)
```

### See Also {#see-also}

* class [MapiMessage](../../mapimessage/)
* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)
