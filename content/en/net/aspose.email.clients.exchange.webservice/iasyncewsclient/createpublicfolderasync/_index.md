---
title: "IAsyncEwsClient.CreatePublicFolderAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "IAsyncEwsClient method. Creates the specified public folder in the root public folder"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iasyncewsclient/createpublicfolderasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iasyncewsclient/createpublicfolderasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:56:58+00:00"
---
## CreatePublicFolderAsync(string, ExchangeFolderPermissionCollection, ExchangeFolderType, string, CancellationToken) {#createpublicfolderasync}

Creates the specified public folder in the root public folder

```csharp
public Task<ExchangeFolderInfo> CreatePublicFolderAsync(string name, 
    ExchangeFolderPermissionCollection permissions, ExchangeFolderType folderType, 
    string parentFolderUri = null, CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | String | A name of new folder |
| permissions | ExchangeFolderPermissionCollection | A permission on new folder |
| folderType | ExchangeFolderType | Type of folder |
| parentFolderUri | String | The URI of parent folder |
| cancellationToken | CancellationToken | The cancellation token. |

### Return Value {#return-value}

Returns folder information

### See Also {#see-also}

* class [ExchangeFolderInfo](../../../aspose.email.clients.exchange/exchangefolderinfo/)
* class [ExchangeFolderPermissionCollection](../../../aspose.email.clients.exchange/exchangefolderpermissioncollection/)
* enum [ExchangeFolderType](../../../aspose.email.clients.exchange/exchangefoldertype/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)

---

## CreatePublicFolderAsync(string, ExchangeFolderPermissionCollection, string, CancellationToken) {#createpublicfolderasync_1}

Creates the specified public folder in the root public folder

```csharp
public Task<ExchangeFolderInfo> CreatePublicFolderAsync(string name, 
    ExchangeFolderPermissionCollection permissions, string parentFolderUri = null, 
    CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | String | A name of new folder |
| permissions | ExchangeFolderPermissionCollection | A permission on new folder |
| parentFolderUri | String | The URI of parent folder |
| cancellationToken | CancellationToken | The cancellation token. |

### Return Value {#return-value-1}

Returns folder information

### See Also {#see-also-1}

* class [ExchangeFolderInfo](../../../aspose.email.clients.exchange/exchangefolderinfo/)
* class [ExchangeFolderPermissionCollection](../../../aspose.email.clients.exchange/exchangefolderpermissioncollection/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)
