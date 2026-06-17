---
title: "IAsyncEwsClient.SetReadFlagAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "IAsyncEwsClient method. Marks the specified message as read"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iasyncewsclient/setreadflagasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iasyncewsclient/setreadflagasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:57:43+00:00"
---
## IAsyncEwsClient.SetReadFlagAsync method {#iasyncewsclientsetreadflagasync-method}

Marks the specified message as read.

```csharp
public Task SetReadFlagAsync(string messageUri, bool isRead = true, 
    CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| messageUri | String | A message uri. |
| isRead | Boolean | A value indicating whether the message was read |
| cancellationToken | CancellationToken | The cancellation token. |

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *messageUri* is `null` or `empty`. |

### See Also {#see-also}

* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)
