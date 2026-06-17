---
title: "MapiMessage.DestroyAttachments"
second_title: "Aspose.Email for .NET API Reference"
description: "MapiMessage method. Destroies the attachments in the specified Outlook Message files. DestroyAttachments will ignore the attachment parsing"
type: docs
url: "/net/aspose.email.mapi/mapimessage/destroyattachments/"
source_url: "https://reference.aspose.com/email/net/aspose.email.mapi/mapimessage/destroyattachments/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:29:38+00:00"
---
## MapiMessage.DestroyAttachments method {#mapimessagedestroyattachments-method}

Destroies the attachments in the specified Outlook Message files. DestroyAttachments will ignore the attachment parsing.

```csharp
public static void DestroyAttachments(string path)
```

| Parameter | Type | Description |
| --- | --- | --- |
| path | String | The name of the Outlook Message file. |

## Examples {#examples}

The following exmaple demonstrates how to destroy attachments in Outlook Message files.

[C#]

```csharp
//Destroy attachments from Outlook Message files
MapiMessage.DestroyAttachment(@"c:\outlookmessage.msg");
```

[Visual Basic]

```csharp
'Destroy attachments from Outlook Message files
MapiMessage.DestroyAttachment("c:\outlookmessage.msg")
```

### See Also {#see-also}

* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)
