---
title: "IAsyncEwsClient.CopyItemAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "IAsyncEwsClient method. Copies the item to specified folder"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iasyncewsclient/copyitemasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iasyncewsclient/copyitemasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:56:53+00:00"
---
## IAsyncEwsClient.CopyItemAsync method {#iasyncewsclientcopyitemasync-method}

Copies the item to specified folder

```csharp
public Task<string> CopyItemAsync(string itemUri, string destinationFolderUri, 
    CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| itemUri | String | The item URI |
| destinationFolderUri | String | The destination folder URI |
| cancellationToken | CancellationToken | The cancellation token. |

### Return Value {#return-value}

An uri of the copied message

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *itemUri* is `null` or `empty` |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *destinationFolderUri* is `null` or `empty` |

### See Also {#see-also}

* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)
