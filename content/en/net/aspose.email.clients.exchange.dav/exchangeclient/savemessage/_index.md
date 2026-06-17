---
title: "ExchangeClient.SaveMessage"
second_title: "Aspose.Email for .NET API Reference"
description: "ExchangeClient method. Saves mail message specified by the uri to local file system. The mail message file is RFC 822 compliant format EML. if you want to parse the mail message files use MailMessage"
type: docs
url: "/net/aspose.email.clients.exchange.dav/exchangeclient/savemessage/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.dav/exchangeclient/savemessage/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:54:27+00:00"
---
## SaveMessage(string, string) {#savemessage_1}

Saves mail message specified by the uri to local file system. The mail message file is RFC 822 compliant format (EML). if you want to parse the mail message files, use [`MailMessage`](../../../aspose.email/mailmessage/).

```csharp
public void SaveMessage(string messageUri, string path)
```

| Parameter | Type | Description |
| --- | --- | --- |
| messageUri | String | The Uri of the mail message |
| path | String | The target path to save the message |

### See Also {#see-also}

* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)

---

## SaveMessage(string, Stream) {#savemessage}

Saves the message.

```csharp
public void SaveMessage(string messageUri, Stream stream)
```

| Parameter | Type | Description |
| --- | --- | --- |
| messageUri | String | The message URI. |
| stream | Stream | The stream. |

### See Also {#see-also-1}

* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)
