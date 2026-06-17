---
title: "IEWSClient.UpdateItems"
second_title: "Aspose.Email for .NET API Reference"
description: "IEWSClient method. Updates the specified items in to a mailbox"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iewsclient/updateitems/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iewsclient/updateitems/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:00:01+00:00"
---
## IEWSClient.UpdateItems method {#iewsclientupdateitems-method}

Updates the specified items in to a mailbox

```csharp
public ExchangeUploadItemResult[] UpdateItems(ExchangeStreamedItem[] items, string parentFolderUri)
```

| Parameter | Type | Description |
| --- | --- | --- |
| items | ExchangeStreamedItem[] | An items to be updated |
| parentFolderUri | String | Specifies the folder that contains the items to update |

### Return Value {#return-value}

An array of [`ExchangeUploadItemResult`](../../exchangeuploaditemresult/)

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *items* is `null` |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *items* is `empty` |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *parentFolderUri* is `null` or `empty` |

### See Also {#see-also}

* class [ExchangeUploadItemResult](../../exchangeuploaditemresult/)
* class [ExchangeStreamedItem](../../exchangestreameditem/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)
