---
title: "IAsyncEwsClient.DeleteConversationItemsAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "IAsyncEwsClient method. Deletes the conversation items which are located in the specified folder"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iasyncewsclient/deleteconversationitemsasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iasyncewsclient/deleteconversationitemsasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:57:00+00:00"
---
## IAsyncEwsClient.DeleteConversationItemsAsync method {#iasyncewsclientdeleteconversationitemsasync-method}

Deletes the conversation items, which are located in the specified folder

```csharp
public Task DeleteConversationItemsAsync(string conversationId, string contextFolderId = null, 
    CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| conversationId | String | Id of conversation to delete |
| contextFolderId | String | Id of folder in which delete conversation items. Note: If it’s set to null(or empty), all conversation items will be deleted |
| cancellationToken | CancellationToken | The cancellation token. |

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *conversationId* is `null` or `empty` |

### See Also {#see-also}

* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)
