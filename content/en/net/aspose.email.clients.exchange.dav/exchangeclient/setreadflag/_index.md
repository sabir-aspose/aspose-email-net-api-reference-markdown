---
title: "ExchangeClient.SetReadFlag"
second_title: "Aspose.Email for .NET API Reference"
description: "ExchangeClient method. Marks the specifeid message as read"
type: docs
url: "/net/aspose.email.clients.exchange.dav/exchangeclient/setreadflag/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.dav/exchangeclient/setreadflag/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:54:30+00:00"
---
## SetReadFlag(string) {#setreadflag}

Marks the specifeid message as read.

```csharp
public void SetReadFlag(string messageUri)
```

| Parameter | Type | Description |
| --- | --- | --- |
| messageUri | String | A message uri. |

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *messageUri* is `null` or `empty`. |

### See Also {#see-also}

* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)

---

## SetReadFlag(string, bool) {#setreadflag_1}

Marks the specifeid message as read.

```csharp
public void SetReadFlag(string messageUri, bool suppressReceipt)
```

| Parameter | Type | Description |
| --- | --- | --- |
| messageUri | String | A message uri. |
| suppressReceipt | Boolean | A value indicating whether the sending a read receipt should be suppressed. |

### Exceptions {#exceptions-1}

| exception | condition |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *messageUri* is `null` or `empty`. |

### See Also {#see-also-1}

* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)
