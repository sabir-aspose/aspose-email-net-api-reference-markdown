---
title: "IEWSClient.UpdateDelegate"
second_title: "Aspose.Email for .NET API Reference"
description: "IEWSClient method. Updates the delegate user settings who is granted access on the specified mailbox"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iewsclient/updatedelegate/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iewsclient/updatedelegate/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:59:58+00:00"
---
## IEWSClient.UpdateDelegate method {#iewsclientupdatedelegate-method}

Updates the delegate user settings who is granted access on the specified mailbox.

```csharp
public void UpdateDelegate(ExchangeDelegateUser delegateUser, string mailbox)
```

| Parameter | Type | Description |
| --- | --- | --- |
| delegateUser | ExchangeDelegateUser | A new settings of delegate user. |
| mailbox | String | A mailbox on which the delegate user is granted access. |

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *delegateUser* is `null`. |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *mailbox* is `null` or `empty`. |

### See Also {#see-also}

* class [ExchangeDelegateUser](../../exchangedelegateuser/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)
