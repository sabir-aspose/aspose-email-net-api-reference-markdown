---
title: "Interface IOutputHandler"
second_title: "Aspose.Email for .NET API Reference"
description: "Aspose.Email.LowCode.IOutputHandler interface. Defines an interface for handling output streams by name. Implementations may write to files memory or other destinations"
type: docs
url: "/net/aspose.email.lowcode/ioutputhandler/"
source_url: "https://reference.aspose.com/email/net/aspose.email.lowcode/ioutputhandler/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:22:09+00:00"
---
## IOutputHandler interface {#ioutputhandler-interface}

Defines an interface for handling output streams by name. Implementations may write to files, memory, or other destinations.

```csharp
public interface IOutputHandler
```

## Methods {#methods}

| Name | Description |
| --- | --- |
| [AddOutputStream](../../aspose.email.lowcode/ioutputhandler/addoutputstream/#addoutputstream_1)(string, Action<Stream>) | Adds a named output stream using a synchronous write action. |
| [AddOutputStream](../../aspose.email.lowcode/ioutputhandler/addoutputstream/#addoutputstream)(string, Func<Stream, Task>) | Adds a named output stream using an asynchronous write action. |

## Remarks {#remarks}

For a file-based implementation, see [`FolderOutputHandler`](../folderoutputhandler/).

## Examples {#examples}

Example usage with a file-based handler:

```csharp
IOutputHandler handler = new FolderOutputHandler("C:\\Output");
await handler.AddOutputStream("example.txt", async stream =>
{
    using var writer = new StreamWriter(stream);
    await writer.WriteLineAsync("Example text");
});
```

### See Also {#see-also}

* namespace [Aspose.Email.LowCode](../../aspose.email.lowcode/)
* assembly [Aspose.Email](../../)
