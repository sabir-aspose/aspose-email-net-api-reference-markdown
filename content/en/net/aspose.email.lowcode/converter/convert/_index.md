---
title: "Converter.Convert"
second_title: "Aspose.Email for .NET API Reference"
description: "Converter method. Detects the email file type based on its extension and delegates to the appropriate converter"
type: docs
url: "/net/aspose.email.lowcode/converter/convert/"
source_url: "https://reference.aspose.com/email/net/aspose.email.lowcode/converter/convert/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:22:00+00:00"
---
## Converter.Convert method {#converterconvert-method}

Detects the email file type based on its extension and delegates to the appropriate converter.

```csharp
public static Task Convert(Stream input, string nameWithExtension, IOutputHandler handler, 
    string outputType)
```

| Parameter | Type | Description |
| --- | --- | --- |
| input | Stream | The input stream representing the email file. |
| nameWithExtension | String | The original name of the file with its extension. |
| handler | IOutputHandler | The output handler responsible for writing the converted file. |
| outputType | String | The desired output format (e.g., “eml”, “msg”, “html”). |

### Return Value {#return-value}

A task that represents the asynchronous conversion operation.

## Examples {#examples}

```csharp
using var input = File.OpenRead("email.msg");
var outputHandler = new FolderOutputHandler("C:\\Output");
await Converter.Convert(input, "email.msg", outputHandler, "eml");
```

### See Also {#see-also}

* interface [IOutputHandler](../../ioutputhandler/)
* class [Converter](../)
* namespace [Aspose.Email.LowCode](../../converter/)
* assembly [Aspose.Email](../../../)
