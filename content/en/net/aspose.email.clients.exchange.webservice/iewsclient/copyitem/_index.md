---
title: "IEWSClient.CopyItem"
second_title: "Aspose.Email for .NET API Reference"
description: "IEWSClient method. Copies the item to specified folder"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iewsclient/copyitem/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iewsclient/copyitem/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:58:05+00:00"
---
## IEWSClient.CopyItem method {#iewsclientcopyitem-method}

Copies the item to specified folder

```csharp
public string CopyItem(string itemUri, string destinationFolderUri)
```

| Parameter | Type | Description |
| --- | --- | --- |
| itemUri | String | The item URI |
| destinationFolderUri | String | The destination folder URI |

### Return Value {#return-value}

An uri of the copied message

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *itemUri* is `null` or `empty` |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *destinationFolderUri* is `null` or `empty` |

### See Also {#see-also}

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)
