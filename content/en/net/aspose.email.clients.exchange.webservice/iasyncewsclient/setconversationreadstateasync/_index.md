---
title: "IAsyncEwsClient.SetConversationReadStateAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "IAsyncEwsClient method. Set read state of the conversation items which are located in the specified folder to the specified value"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iasyncewsclient/setconversationreadstateasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iasyncewsclient/setconversationreadstateasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:57:43+00:00"
---
## IAsyncEwsClient.SetConversationReadStateAsync method {#iasyncewsclientsetconversationreadstateasync-method}

Set read state of the conversation items, which are located in the specified folder, to the specified value

```csharp
public Task SetConversationReadStateAsync(string conversationId, bool isRead = true, 
    string contextFolderId = null, CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| conversationId | String | Id of conversation to be changed |
| isRead | Boolean | A flag that enables setting the read state of items in a conversation. |
| contextFolderId | String | Id of folder in which conversation items are located. Note: If it’s set to null(or empty), all conversation items will be copied |
| cancellationToken | CancellationToken | The cancellation token. |

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *conversationId* is `null` or `empty` |

### See Also {#see-also}

* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)
