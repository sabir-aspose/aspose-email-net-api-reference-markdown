---
title: "MapiMessageItemBase.SetBodyContent"
second_title: "Aspose.Email for .NET API Reference"
description: "MapiMessageItemBase method. Sets the content of the body"
type: docs
url: "/net/aspose.email.mapi/mapimessageitembase/setbodycontent/"
source_url: "https://reference.aspose.com/email/net/aspose.email.mapi/mapimessageitembase/setbodycontent/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:30:28+00:00"
---
## SetBodyContent(string, BodyContentType) {#setbodycontent}

Sets the content of the body.

```csharp
public virtual void SetBodyContent(string content, BodyContentType contentType)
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
* class [MapiMessageItemBase](../)
* namespace [Aspose.Email.Mapi](../../mapimessageitembase/)
* assembly [Aspose.Email](../../../)

---

## SetBodyContent(string, BodyContentType, bool) {#setbodycontent_1}

Sets the content of the body.

```csharp
public virtual void SetBodyContent(string content, BodyContentType contentType, bool compression)
```

| Parameter | Type | Description |
| --- | --- | --- |
| content | String | The content. |
| contentType | BodyContentType | Type of the content. |
| compression | Boolean | Specify that the content should be compressed. |

### Exceptions {#exceptions-1}

| exception | condition |
| --- | --- |
| ArgumentNullException | throws if the specified content string is null or empty. |

## Remarks {#remarks-1}

It is provided for setting of the content of the body message in RTF, HTML or Plain Text formats. When setting a value, the values of PR_RTF_COMPRESSED, PR_RTF_DECOMPRESSES, PR_BODY properties are updated as well. Note, after the value in HTML format is set, BodyRtf property returns the value which is encoded within RTF.

### See Also {#see-also-1}

* enum [BodyContentType](../../bodycontenttype/)
* class [MapiMessageItemBase](../)
* namespace [Aspose.Email.Mapi](../../mapimessageitembase/)
* assembly [Aspose.Email](../../../)
