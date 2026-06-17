---
title: "IAsyncEwsClient.FindConversationsAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "IAsyncEwsClient method. Finds conversations in the specified folder"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iasyncewsclient/findconversationsasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iasyncewsclient/findconversationsasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:57:11+00:00"
---
## IAsyncEwsClient.FindConversationsAsync method {#iasyncewsclientfindconversationsasync-method}

Finds conversations in the specified folder

```csharp
public Task<ExchangeConversation[]> FindConversationsAsync(string folderId, 
    CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| folderId | String | An id of folder in which search |
| cancellationToken | CancellationToken | The cancellation token. |

### Return Value {#return-value}

An array of found [`ExchangeConversation`](../../exchangeconversation/)

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *folderId* is `null` or `empty` |

### See Also {#see-also}

* class [ExchangeConversation](../../exchangeconversation/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)
