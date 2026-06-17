---
title: "IOutputHandler.AddOutputStream"
second_title: "Aspose.Email for .NET API Reference"
description: "IOutputHandler method. Adds a named output stream using an asynchronous write action"
type: docs
url: "/net/aspose.email.lowcode/ioutputhandler/addoutputstream/"
source_url: "https://reference.aspose.com/email/net/aspose.email.lowcode/ioutputhandler/addoutputstream/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:22:09+00:00"
---
## AddOutputStream(string, Func<Stream, Task>) {#addoutputstream}

Adds a named output stream using an asynchronous write action.

```csharp
public Task AddOutputStream(string name, Func<Stream, Task> writeAction)
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | String | The name of the output stream (e.g. file name). |
| writeAction | Func`2 | An asynchronous function that writes to the provided stream. |

### Return Value {#return-value}

A task representing the asynchronous operation.

### See Also {#see-also}

* interface [IOutputHandler](../)
* namespace [Aspose.Email.LowCode](../../ioutputhandler/)
* assembly [Aspose.Email](../../../)

---

## AddOutputStream(string, Action<Stream>) {#addoutputstream_1}

Adds a named output stream using a synchronous write action.

```csharp
public void AddOutputStream(string name, Action<Stream> writeAction)
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | String | The name of the output stream (e.g. file name). |
| writeAction | Action`1 | A synchronous action that writes to the provided stream. |

### See Also {#see-also-1}

* interface [IOutputHandler](../)
* namespace [Aspose.Email.LowCode](../../ioutputhandler/)
* assembly [Aspose.Email](../../../)
