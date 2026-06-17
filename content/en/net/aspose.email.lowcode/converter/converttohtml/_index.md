---
title: "Converter.ConvertToHtml"
second_title: "Aspose.Email for .NET API Reference"
description: "Converter method. Converts an email message to HTML format"
type: docs
url: "/net/aspose.email.lowcode/converter/converttohtml/"
source_url: "https://reference.aspose.com/email/net/aspose.email.lowcode/converter/converttohtml/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:22:03+00:00"
---
## Converter.ConvertToHtml method {#converterconverttohtml-method}

Converts an email message to HTML format.

```csharp
public static Task ConvertToHtml(Stream input, string nameWithExtension, IOutputHandler handler)
```

| Parameter | Type | Description |
| --- | --- | --- |
| input | Stream | The email input stream. |
| nameWithExtension | String | Original file name. |
| handler | IOutputHandler | Output handler that will receive the .html file. |

### Return Value {#return-value}

A completed task.

## Examples {#examples}

```csharp
using var input = File.OpenRead("mail.msg");
var handler = new FolderOutputHandler("C:\\Out");
await Converter.ConvertToHtml(input, "mail.msg", handler);
```

### See Also {#see-also}

* interface [IOutputHandler](../../ioutputhandler/)
* class [Converter](../)
* namespace [Aspose.Email.LowCode](../../converter/)
* assembly [Aspose.Email](../../../)
