---
title: "Class FolderOutputHandler"
second_title: "Aspose.Email for .NET API Reference"
description: "Aspose.Email.LowCode.FolderOutputHandler class. An implementation of IOutputHandler that writes output streams to files in a specified folder"
type: docs
url: "/net/aspose.email.lowcode/folderoutputhandler/"
source_url: "https://reference.aspose.com/email/net/aspose.email.lowcode/folderoutputhandler/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:22:06+00:00"
---
## FolderOutputHandler class {#folderoutputhandler-class}

An implementation of [`IOutputHandler`](../ioutputhandler/) that writes output streams to files in a specified folder.

```csharp
public class FolderOutputHandler : IOutputHandler
```

## Constructors {#constructors}

| Name | Description |
| --- | --- |
| [FolderOutputHandler](folderoutputhandler/)(string) | Initializes a new instance of the `FolderOutputHandler` class with the specified output folder path. |

## Properties {#properties}

| Name | Description |
| --- | --- |
| [Path](../../aspose.email.lowcode/folderoutputhandler/path/) { get; set; } | Gets or sets the target folder path where output files will be written. |

## Methods {#methods}

| Name | Description |
| --- | --- |
| [AddOutputStream](../../aspose.email.lowcode/folderoutputhandler/addoutputstream/#addoutputstream_1)(string, Action<Stream>) |  |
| [AddOutputStream](../../aspose.email.lowcode/folderoutputhandler/addoutputstream/#addoutputstream)(string, Func<Stream, Task>) |  |

## Examples {#examples}

Example usage:

```csharp
var outputHandler = new FolderOutputHandler("C:\\Output");
await outputHandler.AddOutputStream("example.txt", async stream =>
{
    using var writer = new StreamWriter(stream);
    await writer.WriteLineAsync("Hello from async!");
});

outputHandler.AddOutputStream("example_sync.txt", stream =>
{
    using var writer = new StreamWriter(stream);
    writer.WriteLine("Hello from sync!");
});
```

### See Also {#see-also}

* interface [IOutputHandler](../ioutputhandler/)
* namespace [Aspose.Email.LowCode](../../aspose.email.lowcode/)
* assembly [Aspose.Email](../../)
