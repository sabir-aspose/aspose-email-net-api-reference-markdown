---
title: "IEWSClient.ListDelegates"
second_title: "Aspose.Email for .NET API Reference"
description: "IEWSClient method. Lists the users who are granted access on the specified mailbox"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iewsclient/listdelegates/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iewsclient/listdelegates/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:59:12+00:00"
---
## IEWSClient.ListDelegates method {#iewsclientlistdelegates-method}

Lists the users who are granted access on the specified mailbox.

```csharp
public ExchangeDelegateUserCollection ListDelegates(string mailbox)
```

| Parameter | Type | Description |
| --- | --- | --- |
| mailbox | String | A mailbox. |

### Return Value {#return-value}

A [`ExchangeDelegateUserCollection`](../../exchangedelegateusercollection/) representing the delegate users.

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *mailbox* is `null` or `empty`. |

### See Also {#see-also}

* class [ExchangeDelegateUserCollection](../../exchangedelegateusercollection/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)
