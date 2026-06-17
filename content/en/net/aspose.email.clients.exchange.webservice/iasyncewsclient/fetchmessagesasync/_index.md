---
title: "IAsyncEwsClient.FetchMessagesAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "IAsyncEwsClient method. Fetches the specified messages"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iasyncewsclient/fetchmessagesasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iasyncewsclient/fetchmessagesasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:57:10+00:00"
---
## IAsyncEwsClient.FetchMessagesAsync method {#iasyncewsclientfetchmessagesasync-method}

Fetches the specified messages.

```csharp
public Task<MailMessageCollection> FetchMessagesAsync(IEnumerable<string> uris, 
    IEnumerable<PropertyDescriptor> extendedProperties = null, 
    CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| uris | IEnumerable`1 | A IEnumerable containing message uris to be retrieved |
| extendedProperties | IEnumerable`1 | An enumeration of extended properties |
| cancellationToken | CancellationToken | The cancellation token. |

### Return Value {#return-value}

A [`MailMessageCollection`](../../../aspose.email/mailmessagecollection/) containing fetched messages

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *uris* is `null` |

### See Also {#see-also}

* class [MailMessageCollection](../../../aspose.email/mailmessagecollection/)
* class [PropertyDescriptor](../../../aspose.email.mapi/propertydescriptor/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)
