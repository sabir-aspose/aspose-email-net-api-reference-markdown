---
title: "Class Appender"
second_title: "Aspose.Email for .NET API Reference"
description: "Aspose.Email.Tools.Logging.Appender class. Represents the base class for Appender"
type: docs
url: "/net/aspose.email.tools.logging/appender/"
source_url: "https://reference.aspose.com/email/net/aspose.email.tools.logging/appender/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:47:35+00:00"
---
## Appender class {#appender-class}

Represents the base class for Appender.

```csharp
public abstract class Appender : IAppender, IDisposable
```

## Properties {#properties}

| Name | Description |
| --- | --- |
| [Formatter](../../aspose.email.tools.logging/appender/formatter/) { get; set; } | Gets or sets the formatter. |

## Methods {#methods}

| Name | Description |
| --- | --- |
| abstract [Append](../../aspose.email.tools.logging/appender/append/)(LogEntry) | Appends the specified log entry to the appender. |
| virtual [AppendHeader](../../aspose.email.tools.logging/appender/appendheader/)() | Starts log file with specific header. |
| virtual [Close](../../aspose.email.tools.logging/appender/close/)() | Closes the appender. |
| [Dispose](../../aspose.email.tools.logging/appender/dispose/)() | Releases the unmanaged resources used by the Appender. |
| virtual [Initialize](../../aspose.email.tools.logging/appender/initialize/)() | Initializes the appender instance. |

### See Also {#see-also}

* interface [IAppender](../iappender/)
* namespace [Aspose.Email.Tools.Logging](../../aspose.email.tools.logging/)
* assembly [Aspose.Email](../../)
