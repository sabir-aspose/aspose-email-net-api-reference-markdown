---
title: "IAsyncEwsClient.GetContactsAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "IAsyncEwsClient method. Lists contacts located in the specified folder on server"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iasyncewsclient/getcontactsasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iasyncewsclient/getcontactsasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:57:16+00:00"
---
## IAsyncEwsClient.GetContactsAsync method {#iasyncewsclientgetcontactsasync-method}

Lists contacts located in the specified folder on server

```csharp
public Task<Contact[]> GetContactsAsync(string folder, 
    ExchangeListContactsOptions options = ExchangeListContactsOptions.FetchPhoto, 
    CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| folder | String | A folder to search contacts in |
| options | ExchangeListContactsOptions | Enumerates the list contacts options |
| cancellationToken | CancellationToken | The cancellation token |

### Return Value {#return-value}

An array of read [`Contact`](../../../aspose.email.personalinfo/contact/) that represents contact information

### See Also {#see-also}

* class [Contact](../../../aspose.email.personalinfo/contact/)
* enum [ExchangeListContactsOptions](../../exchangelistcontactsoptions/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)
