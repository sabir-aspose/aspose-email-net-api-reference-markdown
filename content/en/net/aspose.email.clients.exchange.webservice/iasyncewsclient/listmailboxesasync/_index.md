---
title: "IAsyncEwsClient.ListMailboxesAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "IAsyncEwsClient method. Lists mailboxes having smtp addresses. Note the maximum count of returned contacts is 100. This is a restriction of used EWS operation"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iasyncewsclient/listmailboxesasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iasyncewsclient/listmailboxesasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:57:25+00:00"
---
## IAsyncEwsClient.ListMailboxesAsync method {#iasyncewsclientlistmailboxesasync-method}

Lists mailboxes having smtp addresses. Note: the maximum count of returned contacts is 100. This is a restriction of used EWS operation.

```csharp
public Task<MapiContactCollection> ListMailboxesAsync(string filter = null, 
    CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filter | String | Filter string |
| cancellationToken | CancellationToken | The cancellation token |

### Return Value {#return-value}

A [`MapiContactCollection`](../../../aspose.email.mapi/mapicontactcollection/) that represents contact information

### See Also {#see-also}

* class [MapiContactCollection](../../../aspose.email.mapi/mapicontactcollection/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)
