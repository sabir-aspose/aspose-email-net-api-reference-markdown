---
title: "IAsyncEwsClient.GetMailboxesAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "IAsyncEwsClient method. Lists mailboxes having smtp addresses. Note the maximum count of returned contacts is 100. This is a restriction of used EWS operation"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iasyncewsclient/getmailboxesasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iasyncewsclient/getmailboxesasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:57:19+00:00"
---
## IAsyncEwsClient.GetMailboxesAsync method {#iasyncewsclientgetmailboxesasync-method}

Lists mailboxes having smtp addresses. Note: the maximum count of returned contacts is 100. This is a restriction of used EWS operation.

```csharp
public Task<Contact[]> GetMailboxesAsync(CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| cancellationToken | CancellationToken | The cancellation token |

### Return Value {#return-value}

Contacts that represent contact information

### See Also {#see-also}

* class [Contact](../../../aspose.email.personalinfo/contact/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)
