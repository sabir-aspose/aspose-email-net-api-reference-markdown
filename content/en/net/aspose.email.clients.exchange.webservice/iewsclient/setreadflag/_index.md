---
title: "IEWSClient.SetReadFlag"
second_title: "Aspose.Email for .NET API Reference"
description: "IEWSClient method. Sets the read flag"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iewsclient/setreadflag/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iewsclient/setreadflag/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:59:52+00:00"
---
## SetReadFlag(string) {#setreadflag}

Sets the read flag.

```csharp
public void SetReadFlag(string messageUri)
```

| Parameter | Type | Description |
| --- | --- | --- |
| messageUri | String | The message URI. |

### See Also {#see-also}

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## SetReadFlag(string, bool) {#setreadflag_1}

Marks the specifeid message as read.

```csharp
public void SetReadFlag(string messageUri, bool isRead)
```

| Parameter | Type | Description |
| --- | --- | --- |
| messageUri | String | A message uri. |
| isRead | Boolean | A value indicating whether the message was read |

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *messageUri* is `null` or `empty`. |

### See Also {#see-also-1}

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)
