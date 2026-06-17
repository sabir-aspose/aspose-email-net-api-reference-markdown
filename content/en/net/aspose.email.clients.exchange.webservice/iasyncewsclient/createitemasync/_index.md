---
title: "IAsyncEwsClient.CreateItemAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "IAsyncEwsClient method. Creates the given item in the specified folder"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iasyncewsclient/createitemasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iasyncewsclient/createitemasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:56:56+00:00"
---
## IAsyncEwsClient.CreateItemAsync method {#iasyncewsclientcreateitemasync-method}

Creates the given item in the specified folder.

```csharp
public Task<string> CreateItemAsync(MapiMessageItemBase item, string folderUri = null, 
    CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | MapiMessageItemBase | An item to create. |
| folderUri | String | A folder Uri where item should be created. |
| cancellationToken | CancellationToken | The cancellation token. |

### Return Value {#return-value}

The item Uri

### See Also {#see-also}

* class [MapiMessageItemBase](../../../aspose.email.mapi/mapimessageitembase/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)
