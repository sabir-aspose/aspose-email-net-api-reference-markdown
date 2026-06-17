---
title: "IEWSClient.FindConversations"
second_title: "Aspose.Email for .NET API Reference"
description: "IEWSClient method. Finds conversations in the specified folder"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iewsclient/findconversations/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iewsclient/findconversations/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:58:44+00:00"
---
## IEWSClient.FindConversations method {#iewsclientfindconversations-method}

Finds conversations in the specified folder

```csharp
public ExchangeConversation[] FindConversations(string folderId)
```

| Parameter | Type | Description |
| --- | --- | --- |
| folderId | String | An id of folder in which search |

### Return Value {#return-value}

An array of found [`ExchangeConversation`](../../exchangeconversation/)

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *folderId* is `null` or `empty` |

### See Also {#see-also}

* class [ExchangeConversation](../../exchangeconversation/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)
