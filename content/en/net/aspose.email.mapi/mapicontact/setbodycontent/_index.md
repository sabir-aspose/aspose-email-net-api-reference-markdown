---
title: "MapiContact.SetBodyContent"
second_title: "Aspose.Email for .NET API Reference"
description: "MapiContact method. Sets the content of the body"
type: docs
url: "/net/aspose.email.mapi/mapicontact/setbodycontent/"
source_url: "https://reference.aspose.com/email/net/aspose.email.mapi/mapicontact/setbodycontent/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:26:46+00:00"
---
## MapiContact.SetBodyContent method {#mapicontactsetbodycontent-method}

Sets the content of the body.

```csharp
public override void SetBodyContent(string content, BodyContentType contentType)
```

| Parameter | Type | Description |
| --- | --- | --- |
| content | String | The content. |
| contentType | BodyContentType | Type of the content. |

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| ArgumentNullException | throws if the specified content string is null or empty. |

## Remarks {#remarks}

It is provided for setting of the content of the body message in RTF, HTML or Plain Text formats. When setting a value, the values of PR_RTF_COMPRESSED, PR_RTF_DECOMPRESSES, PR_BODY properties are updated as well. Note, after the value in HTML format is set, BodyRtf property returns the value which is encoded within RTF.

### See Also {#see-also}

* enum [BodyContentType](../../bodycontenttype/)
* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)
