---
title: "IAsyncEwsClient.GetMailboxInfoAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "IAsyncEwsClient method. Gets the mailbox information"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iasyncewsclient/getmailboxinfoasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iasyncewsclient/getmailboxinfoasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:57:19+00:00"
---
## IAsyncEwsClient.GetMailboxInfoAsync method {#iasyncewsclientgetmailboxinfoasync-method}

Gets the mailbox information

```csharp
public Task<ExchangeMailboxInfo> GetMailboxInfoAsync(string mailbox = null, 
    CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| mailbox | String | A mailbox to read from. Note: if mailbox is set to `null` or `empty` the default mailbox will be used |
| cancellationToken | CancellationToken | The cancellation token. |

### Return Value {#return-value}

[`ExchangeMailboxInfo`](../../../aspose.email.clients.exchange/exchangemailboxinfo/) that represents mailbox information

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| [ExchangeException](../../../aspose.email/exchangeexception/) | Mailbox information can not be read. |

### See Also {#see-also}

* class [ExchangeMailboxInfo](../../../aspose.email.clients.exchange/exchangemailboxinfo/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)
