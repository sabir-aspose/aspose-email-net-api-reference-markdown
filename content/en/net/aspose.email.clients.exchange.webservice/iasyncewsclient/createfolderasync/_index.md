---
title: "IAsyncEwsClient.CreateFolderAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "IAsyncEwsClient method. Creates the new folder"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iasyncewsclient/createfolderasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iasyncewsclient/createfolderasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:56:55+00:00"
---
## IAsyncEwsClient.CreateFolderAsync method {#iasyncewsclientcreatefolderasync-method}

Creates the new folder

```csharp
public Task<ExchangeFolderInfo> CreateFolderAsync(string parentFolderUri, string name, 
    ExchangeFolderPermissionCollection permissions = null, string folderClass = null, 
    CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| parentFolderUri | String | The URI of parent folder |
| name | String | The name of new folder |
| permissions | ExchangeFolderPermissionCollection | A permission on new folder |
| folderClass | String | The class of new folder |
| cancellationToken | CancellationToken | The cancellation token. |

### Return Value {#return-value}

Returns folder information

### See Also {#see-also}

* class [ExchangeFolderInfo](../../../aspose.email.clients.exchange/exchangefolderinfo/)
* class [ExchangeFolderPermissionCollection](../../../aspose.email.clients.exchange/exchangefolderpermissioncollection/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)
