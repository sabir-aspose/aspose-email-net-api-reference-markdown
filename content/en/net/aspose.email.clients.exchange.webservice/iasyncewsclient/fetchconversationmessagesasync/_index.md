---
title: "IAsyncEwsClient.FetchConversationMessagesAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "IAsyncEwsClient method. Fetches the specified conversation messages"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iasyncewsclient/fetchconversationmessagesasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iasyncewsclient/fetchconversationmessagesasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:57:07+00:00"
---
## IAsyncEwsClient.FetchConversationMessagesAsync method {#iasyncewsclientfetchconversationmessagesasync-method}

Fetches the specified conversation messages

```csharp
public Task<MailMessageCollection> FetchConversationMessagesAsync(string conversationId, 
    CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| conversationId | String | Id of conversation |
| cancellationToken | CancellationToken | The cancellation token. |

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *conversationId* is `null` or `empty` |

### See Also {#see-also}

* class [MailMessageCollection](../../../aspose.email/mailmessagecollection/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)
