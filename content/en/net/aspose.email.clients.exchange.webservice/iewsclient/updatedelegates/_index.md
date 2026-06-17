---
title: "IEWSClient.UpdateDelegates"
second_title: "Aspose.Email for .NET API Reference"
description: "IEWSClient method. Updates the delegate users settings who are granted access on the specified mailbox"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iewsclient/updatedelegates/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iewsclient/updatedelegates/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:59:59+00:00"
---
## IEWSClient.UpdateDelegates method {#iewsclientupdatedelegates-method}

Updates the delegate users settings who are granted access on the specified mailbox.

```csharp
public void UpdateDelegates(ExchangeDelegateUserCollection delegateUsers, string mailbox)
```

| Parameter | Type | Description |
| --- | --- | --- |
| delegateUsers | ExchangeDelegateUserCollection | A [`ExchangeDelegateUserCollection`](../../exchangedelegateusercollection/) containing the new settings of delegates. |
| mailbox | String | A mailbox on which the delegate users are granted access. |

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *delegateUsers* is `null`. |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *mailbox* is `null` or `empty`. |

### See Also {#see-also}

* class [ExchangeDelegateUserCollection](../../exchangedelegateusercollection/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)
