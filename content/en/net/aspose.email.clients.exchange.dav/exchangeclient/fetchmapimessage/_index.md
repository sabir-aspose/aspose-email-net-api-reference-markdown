---
title: "ExchangeClient.FetchMapiMessage"
second_title: "Aspose.Email for .NET API Reference"
description: "ExchangeClient method. Fetches the mapi message with specified uri"
type: docs
url: "/net/aspose.email.clients.exchange.dav/exchangeclient/fetchmapimessage/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.dav/exchangeclient/fetchmapimessage/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:54:10+00:00"
---
## ExchangeClient.FetchMapiMessage method {#exchangeclientfetchmapimessage-method}

Fetches the mapi message with specified uri.

```csharp
public MapiMessage FetchMapiMessage(string messageUri)
```

| Parameter | Type | Description |
| --- | --- | --- |
| messageUri | String | The message uri. |

### Return Value {#return-value}

A [`MapiMessage`](../../../aspose.email.mapi/mapimessage/) object contains the message.

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *messageUri* is null |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *messageUri* is empty string |

### See Also {#see-also}

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)
