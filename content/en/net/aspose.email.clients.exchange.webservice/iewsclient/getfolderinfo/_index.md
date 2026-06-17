---
title: "IEWSClient.GetFolderInfo"
second_title: "Aspose.Email for .NET API Reference"
description: "IEWSClient method. Gets the folder information"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iewsclient/getfolderinfo/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iewsclient/getfolderinfo/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:58:52+00:00"
---
## IEWSClient.GetFolderInfo method {#iewsclientgetfolderinfo-method}

Gets the folder information

```csharp
public ExchangeFolderInfo GetFolderInfo(string folder)
```

| Parameter | Type | Description |
| --- | --- | --- |
| folder | String | A folder uri or distinguished folder name |

### Return Value {#return-value}

A [`ExchangeFolderInfo`](../../../aspose.email.clients.exchange/exchangefolderinfo/) that represents the folder information

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *folder* is `null` or `empty` |
| [ExchangeException](../../../aspose.email/exchangeexception/) | Server responded an error message |

### See Also {#see-also}

* class [ExchangeFolderInfo](../../../aspose.email.clients.exchange/exchangefolderinfo/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)
