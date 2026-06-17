---
title: "IAsyncEwsClient.MoveConversationItemsAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "IAsyncEwsClient method. Moves the conversation items which are located in the specified folder into the specified target folder"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iasyncewsclient/moveconversationitemsasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iasyncewsclient/moveconversationitemsasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:57:36+00:00"
---
## IAsyncEwsClient.MoveConversationItemsAsync method {#iasyncewsclientmoveconversationitemsasync-method}

Moves the conversation items, which are located in the specified folder, into the specified target folder

```csharp
public Task MoveConversationItemsAsync(string conversationId, string destinationFolderId, 
    string contextFolderId = null, CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| conversationId | String | Id of conversation to move |
| destinationFolderId | String | Id of folder into which move items |
| contextFolderId | String | Id of folder from which move conversation items. Note: If it’s set to null(or empty), all conversation items will be moved |
| cancellationToken | CancellationToken | The cancellation token. |

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *conversationId* is `null` or `empty` |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *destinationFolderId* is `null` or `empty` |

### See Also {#see-also}

* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)
