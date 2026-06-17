---
title: "MapiMessageItemBase.SetBodyRtf"
second_title: "Aspose.Email for .NET API Reference"
description: "MapiMessageItemBase method. Gets or sets the RTF formatted message text"
type: docs
url: "/net/aspose.email.mapi/mapimessageitembase/setbodyrtf/"
source_url: "https://reference.aspose.com/email/net/aspose.email.mapi/mapimessageitembase/setbodyrtf/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:30:29+00:00"
---
## MapiMessageItemBase.SetBodyRtf method {#mapimessageitembasesetbodyrtf-method}

Gets or sets the RTF formatted message text.

```csharp
public void SetBodyRtf(string content, bool compression)
```

| Parameter | Type | Description |
| --- | --- | --- |
| content | String | The content. |
| compression | Boolean | Specify that the content should be compressed. |

## Remarks {#remarks}

When setting a value, the values of PR_RTF_COMPRESSED, PR_RTF_DECOMPRESSES, PR_BODY properties are updated. A string value being set must have RTF format. Thus, if it is necessary to set a value in HTML format, the value must be first to encoded within RTF, according to RTF Extensions Specification. To set the content of the body message in HTML or Plain Text formats quickly, please, use SetBodyContent method. When setting a null value or empty string, the values of BodyRtf and Body properties are set null.

### See Also {#see-also}

* class [MapiMessageItemBase](../)
* namespace [Aspose.Email.Mapi](../../mapimessageitembase/)
* assembly [Aspose.Email](../../../)
