---
title: "Delegate MessageAcceptanceCallback"
second_title: "Aspose.Email for .NET API Reference"
description: "Callback function which is being called during the conversion process"
type: docs
url: "/net/aspose.email/messageacceptancecallback/"
source_url: "https://reference.aspose.com/email/net/aspose.email/messageacceptancecallback/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:55:37+00:00"
---
## MessageAcceptanceCallback delegate {#messageacceptancecallback-delegate}

Callback function which is being called during the conversion process.

```csharp
public delegate bool MessageAcceptanceCallback(MapiMessage mapiMessage);
```

| Parameter | Type | Description |
| --- | --- | --- |
| mapiMessage | MapiMessage | [`MapiMessage`](../../aspose.email.mapi/mapimessage/) to check. |

### Return Value {#return-value}

If it returns true it indicates that message can be accepted for conversion, otherwise it will be skipped.

### See Also {#see-also}

* class [MapiMessage](../../aspose.email.mapi/mapimessage/)
* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)
