---
title: "MapiMessage.LoadFromTnef"
second_title: "Aspose.Email for .NET API Reference"
description: "MapiMessage method. Loads message from Transport Neutral Encapsulation Format TNEF data structure"
type: docs
url: "/net/aspose.email.mapi/mapimessage/loadfromtnef/"
source_url: "https://reference.aspose.com/email/net/aspose.email.mapi/mapimessage/loadfromtnef/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:29:52+00:00"
---
## LoadFromTnef(Stream) {#loadfromtnef}

Loads message from Transport Neutral Encapsulation Format (TNEF) data structure

```csharp
public static MapiMessage LoadFromTnef(Stream stream)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | Stream | A stream representing message data in TNEF format |

### Return Value {#return-value}

A read [`MapiMessage`](../)

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| ArgumentNullException | *stream* is `null` |
| NotSupportedException | *stream* does not support reading |

### See Also {#see-also}

* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)

---

## LoadFromTnef(string) {#loadfromtnef_1}

Loads message from Transport Neutral Encapsulation Format (TNEF) data structure

```csharp
public static MapiMessage LoadFromTnef(string fileName)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fileName | String | Name of file containing message data in TNEF format |

### Return Value {#return-value-1}

A read [`MapiMessage`](../)

### Exceptions {#exceptions-1}

| exception | condition |
| --- | --- |
| ArgumentException | *fileName* is `null` or `empty` |

### See Also {#see-also-1}

* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)
