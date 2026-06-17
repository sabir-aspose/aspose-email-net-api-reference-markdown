---
title: "Interface IDeliveryServiceClient"
second_title: "Aspose.Email for .NET API Reference"
description: "Aspose.Email.Clients.DeliveryService.IDeliveryServiceClient interface. Represents contract for DeliveryServiceClient"
type: docs
url: "/net/aspose.email.clients.deliveryservice/ideliveryserviceclient/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.deliveryservice/ideliveryserviceclient/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:53:37+00:00"
---
## IDeliveryServiceClient interface {#ideliveryserviceclient-interface}

Represents contract for DeliveryServiceClient

```csharp
public interface IDeliveryServiceClient : IDisposable
```

## Properties {#properties}

| Name | Description |
| --- | --- |
| [EndPoint](../../aspose.email.clients.deliveryservice/ideliveryserviceclient/endpoint/) { get; set; } | Gets or sets DeliveryService endpoint. If not specified, the default is [https://api.mailgun.net](https://api.mailgun.net) for MailGunClient and [https://api.sendgrid.com](https://api.sendgrid.com) for SendGridClient. |

## Methods {#methods}

| Name | Description |
| --- | --- |
| [Send](../../aspose.email.clients.deliveryservice/ideliveryserviceclient/send/)(MailMessage, List<string>, CancellationToken?) | Sends email synchronously |
| [SendAsync](../../aspose.email.clients.deliveryservice/ideliveryserviceclient/sendasync/)(MailMessage, List<string>, CancellationToken?) | Sends email asynchronously |

### See Also {#see-also}

* namespace [Aspose.Email.Clients.DeliveryService](../../aspose.email.clients.deliveryservice/)
* assembly [Aspose.Email](../../)
