---
title: "HtmlSaveOptions.CheckBodyContentEncoding"
second_title: "Aspose.Email for .NET API Reference"
description: "HtmlSaveOptions property. Defines whether need check message body content encoding when saving. By default the value is false"
type: docs
url: "/net/aspose.email/htmlsaveoptions/checkbodycontentencoding/"
source_url: "https://reference.aspose.com/email/net/aspose.email/htmlsaveoptions/checkbodycontentencoding/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:53:34+00:00"
---
## HtmlSaveOptions.CheckBodyContentEncoding property {#htmlsaveoptionscheckbodycontentencoding-property}

Defines whether need check message body content encoding when saving. By default the value is false.

```csharp
public bool CheckBodyContentEncoding { get; set; }
```

## Remarks {#remarks}

If true, it will be check whether the [`HtmlBody`](../../mailmessage/htmlbody/) content encoding matches to the encoding specified by the [`BodyEncoding`](../../mailmessage/bodyencoding/) property. If the HtmlBody content encoding doesn’t match BodyEncoding property, the [`BodyEncoding`](../../mailmessage/bodyencoding/) and [`PreferredTextEncoding`](../../mailmessage/preferredtextencoding/) properties will be changed to default UTF8.

### See Also {#see-also}

* class [HtmlSaveOptions](../)
* namespace [Aspose.Email](../../htmlsaveoptions/)
* assembly [Aspose.Email](../../../)
