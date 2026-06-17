---
title: "MapiMessage.Load"
second_title: "Aspose.Email for .NET API Reference"
description: "MapiMessage method. Loads message from file"
type: docs
url: "/net/aspose.email.mapi/mapimessage/load/"
source_url: "https://reference.aspose.com/email/net/aspose.email.mapi/mapimessage/load/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:29:52+00:00"
---
## Load(string) {#load_2}

Loads message from file.

```csharp
public static MapiMessage Load(string fileName)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fileName | String | Source file pathString. |

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| ArgumentNullException | File name should not be null or empty. |
| NotSupportedException | Stream does not support reading. |
| [FormatNotSupportedException](../../../aspose.email/formatnotsupportedexception/) | Passed message format is not supported. |

### See Also {#see-also}

* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)

---

## Load(Stream) {#load}

Loads message from stream.

```csharp
public static MapiMessage Load(Stream stream)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | Stream | Source streamStream. |

### Exceptions {#exceptions-1}

| exception | condition |
| --- | --- |
| [FormatNotSupportedException](../../../aspose.email/formatnotsupportedexception/) | Passed message format is not supported. |
| ArgumentNullException | Stream should not be null or empty. |
| NotSupportedException | Stream does not support reading. |

### See Also {#see-also-1}

* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)

---

## Load(Stream, LoadOptions) {#load_1}

Loads message from stream with additional options.

```csharp
public static MapiMessage Load(Stream stream, LoadOptions options)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | Stream | Source streamStream. |
| options | LoadOptions | Additional options [`LoadOptions`](../../../aspose.email/loadoptions/). |

### Exceptions {#exceptions-2}

| exception | condition |
| --- | --- |
| [FormatNotSupportedException](../../../aspose.email/formatnotsupportedexception/) | Passed message format is not supported. |
| ArgumentNullException | Stream should not be null or empty. |
| NotSupportedException | Stream does not support reading. |

### See Also {#see-also-2}

* class [LoadOptions](../../../aspose.email/loadoptions/)
* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)

---

## Load(string, LoadOptions) {#load_3}

Loads message from file with additional options.

```csharp
public static MapiMessage Load(string fileName, LoadOptions options)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fileName | String | Source file pathString. |
| options | LoadOptions | Additional options [`LoadOptions`](../../../aspose.email/loadoptions/). |

### Exceptions {#exceptions-3}

| exception | condition |
| --- | --- |
| ArgumentNullException | File name should not be null or empty. |
| NotSupportedException | Stream does not support reading. |
| [FormatNotSupportedException](../../../aspose.email/formatnotsupportedexception/) | Passed message format is not supported. |

### See Also {#see-also-3}

* class [LoadOptions](../../../aspose.email/loadoptions/)
* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)
