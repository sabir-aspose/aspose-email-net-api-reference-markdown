---
title: "Converter.ConvertToMsg"
second_title: "Aspose.Email for .NET API Reference"
description: "Converter method. Converts an email message to MSG format"
type: docs
url: "/net/aspose.email.lowcode/converter/converttomsg/"
source_url: "https://reference.aspose.com/email/net/aspose.email.lowcode/converter/converttomsg/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:22:05+00:00"
---
## Converter.ConvertToMsg method {#converterconverttomsg-method}

Converts an email message to MSG format.

```csharp
public static Task ConvertToMsg(Stream input, string nameWithExtension, IOutputHandler handler)
```

| Parameter | Type | Description |
| --- | --- | --- |
| input | Stream | The email input stream. |
| nameWithExtension | String | Original file name. |
| handler | IOutputHandler | Output handler that will receive the .msg file. |

### Return Value {#return-value}

A completed task.

## Examples {#examples}

```csharp
using var input = File.OpenRead("message.eml");
var handler = new FolderOutputHandler("C:\\Output");
await Converter.ConvertToMsg(input, "message.eml", handler);
```

### See Also {#see-also}

* interface [IOutputHandler](../../ioutputhandler/)
* class [Converter](../)
* namespace [Aspose.Email.LowCode](../../converter/)
* assembly [Aspose.Email](../../../)
