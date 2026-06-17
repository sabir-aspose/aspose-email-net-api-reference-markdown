---
title: "InlineAttachmentExtractor.EnumerateMsoPackage"
second_title: "Aspose.Email for .NET API Reference"
description: "InlineAttachmentExtractor method. Enumerates the MSO package and returns a dictionary containing files data. The key is file identifier and value contains actual data.Files are usually referenced in message body using the identifiers provided"
type: docs
url: "/net/aspose.email.mapi/inlineattachmentextractor/enumeratemsopackage/"
source_url: "https://reference.aspose.com/email/net/aspose.email.mapi/inlineattachmentextractor/enumeratemsopackage/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:23:38+00:00"
---
## InlineAttachmentExtractor.EnumerateMsoPackage method {#inlineattachmentextractorenumeratemsopackage-method}

Enumerates the MSO package and returns a dictionary containing files data. The key is file identifier and value contains actual data.Files are usually referenced in message body using the identifiers provided.

```csharp
public static IDictionary<string, byte[]> EnumerateMsoPackage(Stream stream)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | Stream | The stream to parse. |

### Return Value {#return-value}

Dictionary with files data.

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| ArgumentNullException | If *stream* is null. |
| InvalidDataException | If given *stream* has data in incorrect format. |

## Remarks {#remarks}

While in evaluation mode only one file is extracted from given MSO stream.

### See Also {#see-also}

* class [InlineAttachmentExtractor](../)
* namespace [Aspose.Email.Mapi](../../inlineattachmentextractor/)
* assembly [Aspose.Email](../../../)
