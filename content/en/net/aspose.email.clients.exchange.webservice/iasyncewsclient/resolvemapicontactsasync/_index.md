---
title: "IAsyncEwsClient.ResolveMapiContactsAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "IAsyncEwsClient method. Resolves ambiguous email addresses and display names Note the maximum count of returned contacts is 100. This is a restriction of used EWS operation"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iasyncewsclient/resolvemapicontactsasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iasyncewsclient/resolvemapicontactsasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:57:39+00:00"
---
## IAsyncEwsClient.ResolveMapiContactsAsync method {#iasyncewsclientresolvemapicontactsasync-method}

Resolves ambiguous e-mail addresses and display names Note: the maximum count of returned contacts is 100. This is a restriction of used EWS operation.

```csharp
public Task<MapiContactCollection> ResolveMapiContactsAsync(string unresolvedEntry, 
    CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| unresolvedEntry | String | A name of contact to resolve |
| cancellationToken | CancellationToken | The cancellation token |

### Return Value {#return-value}

A [`MapiContactCollection`](../../../aspose.email.mapi/mapicontactcollection/) that represents contacts information

### See Also {#see-also}

* class [MapiContactCollection](../../../aspose.email.mapi/mapicontactcollection/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)
