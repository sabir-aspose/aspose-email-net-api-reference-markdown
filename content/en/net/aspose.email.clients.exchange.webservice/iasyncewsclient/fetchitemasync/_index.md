---
title: "IAsyncEwsClient.FetchItemAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "IAsyncEwsClient method. Retrieves the complete item with attachments"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iasyncewsclient/fetchitemasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iasyncewsclient/fetchitemasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:57:08+00:00"
---
## IAsyncEwsClient.FetchItemAsync method {#iasyncewsclientfetchitemasync-method}

Retrieves the complete item with attachments.

```csharp
public Task<MapiMessage> FetchItemAsync(string uri, 
    IEnumerable<PropertyDescriptor> extendedProperties = null, 
    CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| uri | String | The item URI. |
| extendedProperties | IEnumerable`1 | Specified properties to retrieve. |
| cancellationToken | CancellationToken | The cancellation token. |

### Return Value {#return-value}

[`MapiMessage`](../../../aspose.email.mapi/mapimessage/) object.

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | The item URI is null or empty. |

### See Also {#see-also}

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* class [PropertyDescriptor](../../../aspose.email.mapi/propertydescriptor/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)
