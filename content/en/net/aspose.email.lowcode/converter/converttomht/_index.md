---
title: "Converter.ConvertToMht"
second_title: "Aspose.Email for .NET API Reference"
description: "Converter method. Converts an email message to MHT format"
type: docs
url: "/net/aspose.email.lowcode/converter/converttomht/"
source_url: "https://reference.aspose.com/email/net/aspose.email.lowcode/converter/converttomht/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:22:04+00:00"
---
## Converter.ConvertToMht method {#converterconverttomht-method}

Converts an email message to MHT format.

```csharp
public static Task ConvertToMht(Stream input, string nameWithExtension, IOutputHandler handler)
```

| Parameter | Type | Description |
| --- | --- | --- |
| input | Stream | The email input stream. |
| nameWithExtension | String | Original file name. |
| handler | IOutputHandler | Output handler that will receive the .mht file. |

### Return Value {#return-value}

A completed task.

## Examples {#examples}

```csharp
using var input = File.OpenRead("mail.eml");
var handler = new FolderOutputHandler("C:\\Out");
await Converter.ConvertToMht(input, "mail.eml", handler);
```

### See Also {#see-also}

* interface [IOutputHandler](../../ioutputhandler/)
* class [Converter](../)
* namespace [Aspose.Email.LowCode](../../converter/)
* assembly [Aspose.Email](../../../)
