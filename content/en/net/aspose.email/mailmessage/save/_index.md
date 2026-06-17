---
title: "MailMessage.Save"
second_title: "Aspose.Email for .NET API Reference"
description: "MailMessage method. Save message as a file"
type: docs
url: "/net/aspose.email/mailmessage/save/"
source_url: "https://reference.aspose.com/email/net/aspose.email/mailmessage/save/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:55:16+00:00"
---
## Save(string) {#save_2}

Save message as a file

```csharp
public virtual void Save(string fileName)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fileName | String | Name of a file to save message. |

### See Also {#see-also}

* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)

---

## Save(string, SaveOptions) {#save_3}

Save message as a file with additional options.

```csharp
public virtual void Save(string fileName, SaveOptions options)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fileName | String | Stream into which message is saved. |
| options | SaveOptions | Additional options for saving[`SaveOptions`](../../saveoptions/). |

## Examples {#examples}

The following example shows how to save an email message as HTML with embedded images.

[C#]

```csharp
var fileName = "EmailWithAttachEmbedded.eml";
var eml = MailMessage.Load(fileName);

var options = new HtmlSaveOptions()
{
    ResourceRenderingMode = ResourceRenderingMode.EmbedIntoHtml
};

eml.Save($"{fileName}.html", options);
```

[Visual Basic]

```csharp
Dim fileName = "EmailWithAttachEmbedded.eml"
Dim eml = MailMessage.Load(fileName)

Dim options = New HtmlSaveOptions() With {
    .ResourceRenderingMode = ResourceRenderingMode.EmbedIntoHtml
}

eml.Save($"{fileName}.html", options)
```

### See Also {#see-also-1}

* class [SaveOptions](../../saveoptions/)
* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream, SaveOptions) {#save_1}

Save message as a stream with additional options.

```csharp
public virtual void Save(Stream stream, SaveOptions options)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | Stream | Stream into which message is saved. |
| options | SaveOptions | Additional options for saving[`SaveOptions`](../../saveoptions/). |

### See Also {#see-also-2}

* class [SaveOptions](../../saveoptions/)
* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream) {#save}

Save message as a stream

```csharp
public virtual void Save(Stream stream)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | Stream | Stream into which message is saved |

### See Also {#see-also-3}

* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)
