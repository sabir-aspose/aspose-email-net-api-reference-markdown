---
title: "Converter.ConvertToEml"
second_title: "Aspose.Email for .NET API Reference"
description: "Converter method. Converts an email message to EML format"
type: docs
url: "/net/aspose.email.lowcode/converter/converttoeml/"
source_url: "https://reference.aspose.com/email/net/aspose.email.lowcode/converter/converttoeml/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:22:02+00:00"
---
## Converter.ConvertToEml method {#converterconverttoeml-method}

Converts an email message to EML format.

```csharp
public static Task ConvertToEml(Stream input, string nameWithExtension, IOutputHandler handler)
```

| Parameter | Type | Description |
| --- | --- | --- |
| input | Stream | The email input stream. |
| nameWithExtension | String | Original file name. |
| handler | IOutputHandler | Output handler that will receive the .eml file. |

### Return Value {#return-value}

A completed task.

## Examples {#examples}

```csharp
using var input = File.OpenRead("message.msg");
var handler = new FolderOutputHandler("C:\\Output");
await Converter.ConvertToEml(input, "message.msg", handler);
```

### See Also {#see-also}

* interface [IOutputHandler](../../ioutputhandler/)
* class [Converter](../)
* namespace [Aspose.Email.LowCode](../../converter/)
* assembly [Aspose.Email](../../../)
