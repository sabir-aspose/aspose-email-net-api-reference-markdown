---
title: "IAsyncEwsClient.GetContactAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "IAsyncEwsClient method. Retrieves contact information according to specified identifier"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iasyncewsclient/getcontactasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iasyncewsclient/getcontactasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:57:15+00:00"
---
## IAsyncEwsClient.GetContactAsync method {#iasyncewsclientgetcontactasync-method}

Retrieves contact information according to specified identifier.

```csharp
public Task<Contact> GetContactAsync(string contactId, 
    ExchangeListContactsOptions options = ExchangeListContactsOptions.FetchPhoto, 
    CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| contactId | String | Contact identifier. |
| options | ExchangeListContactsOptions | Settings for retrieving contact. |
| cancellationToken | CancellationToken | The cancellation token. |

### Return Value {#return-value}

Contact information

### See Also {#see-also}

* class [Contact](../../../aspose.email.personalinfo/contact/)
* enum [ExchangeListContactsOptions](../../exchangelistcontactsoptions/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)
