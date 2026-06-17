---
title: "IAsyncEwsClient.ListItemsAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "IAsyncEwsClient method. Retrieve list of item URIes in specified folder"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iasyncewsclient/listitemsasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iasyncewsclient/listitemsasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:57:24+00:00"
---
## IAsyncEwsClient.ListItemsAsync method {#iasyncewsclientlistitemsasync-method}

Retrieve list of item URIes in specified folder

```csharp
public Task<string[]> ListItemsAsync(string folder, string mailbox = null, MailQuery query = null, 
    bool recursive = false, CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| folder | String | folder to search items |
| mailbox | String | The mailbox that is used to initialize the folder id class. |
| query | MailQuery | Additional conditions to select items |
| recursive | Boolean | Specifies whether request should be reqursive. |
| cancellationToken | CancellationToken | The cancellation token. |

### Return Value {#return-value}

Returns list of item URIes

### See Also {#see-also}

* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)
