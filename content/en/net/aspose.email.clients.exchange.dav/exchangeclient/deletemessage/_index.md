---
title: "ExchangeClient.DeleteMessage"
second_title: "Aspose.Email for .NET API Reference"
description: "ExchangeClient method. Deletes the mail message"
type: docs
url: "/net/aspose.email.clients.exchange.dav/exchangeclient/deletemessage/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.dav/exchangeclient/deletemessage/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:54:05+00:00"
---
## DeleteMessage(string) {#deletemessage}

Deletes the mail message.

```csharp
public void DeleteMessage(string messageUri)
```

| Parameter | Type | Description |
| --- | --- | --- |
| messageUri | String | The message uri. |

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *messageUri* is `empty`. |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *messageUri* is `null`. |

### See Also {#see-also}

* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessage(string, bool) {#deletemessage_1}

Deletes the mail message.

```csharp
public void DeleteMessage(string messageUri, bool suppressReceipt)
```

| Parameter | Type | Description |
| --- | --- | --- |
| messageUri | String | The message uri. |
| suppressReceipt | Boolean | A value indicating whether the sending a non-read report should be suppressed. |

### Exceptions {#exceptions-1}

| exception | condition |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *messageUri* is `empty`. |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *messageUri* is `null`. |

### See Also {#see-also-1}

* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)
