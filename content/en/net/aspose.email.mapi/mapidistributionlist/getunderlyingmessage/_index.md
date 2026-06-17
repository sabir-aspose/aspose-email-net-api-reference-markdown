---
title: "MapiDistributionList.GetUnderlyingMessage"
second_title: "Aspose.Email for .NET API Reference"
description: "MapiDistributionList method. Retrieves the underlying MapiMessage object"
type: docs
url: "/net/aspose.email.mapi/mapidistributionlist/getunderlyingmessage/"
source_url: "https://reference.aspose.com/email/net/aspose.email.mapi/mapidistributionlist/getunderlyingmessage/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:28:54+00:00"
---
## MapiDistributionList.GetUnderlyingMessage method {#mapidistributionlistgetunderlyingmessage-method}

Retrieves the underlying MapiMessage object.

```csharp
public MapiMessage GetUnderlyingMessage()
```

### Return Value {#return-value}

The [`MapiMessage`](../../mapimessage/) object.

## Examples {#examples}

Retrieves the underlying MAPI message from a MapiDistributionList object and prints out its message class.

[C#]

```csharp
// Retrieve the underlying MAPI message from the MapiDistributionList object
MapiMessage msg = mapiDistributionList.GetUnderlyingMessage();
   
// Print out the message class of the MAPI message
// Will output "IPM.DistList"
Console.WriteLine(msg.MessageClass);
```

[Visual Basic]

```csharp
' Retrieve the underlying MAPI message from the MapiDistributionList object
Dim msg As MapiMessage = mapiDistributionList.GetUnderlyingMessage()

' Print out the message class of the MAPI message
' Will output "IPM.DistList"
Console.WriteLine(msg.MessageClass)
```

### See Also {#see-also}

* class [MapiMessage](../../mapimessage/)
* class [MapiDistributionList](../)
* namespace [Aspose.Email.Mapi](../../mapidistributionlist/)
* assembly [Aspose.Email](../../../)
