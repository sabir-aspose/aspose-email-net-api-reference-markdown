---
title: "Class MailgunClient"
second_title: "Aspose.Email for .NET API Reference"
description: "Aspose.Email.Clients.DeliveryService.Mailgun.MailgunClient class. Represents the Mailgun client"
type: docs
url: "/net/aspose.email.clients.deliveryservice.mailgun/mailgunclient/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.deliveryservice.mailgun/mailgunclient/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:53:12+00:00"
---
## MailgunClient class {#mailgunclient-class}

Represents the Mailgun client

```csharp
public class MailgunClient : IDeliveryServiceClient
```

## Constructors {#constructors}

| Name | Description |
| --- | --- |
| [MailgunClient](mailgunclient/)(string, string, MailgunRegion) | Initializes a new instance of the `MailgunClient` class |

## Properties {#properties}

| Name | Description |
| --- | --- |
| [EndPoint](../../aspose.email.clients.deliveryservice.mailgun/mailgunclient/endpoint/) { get; set; } | Gets or sets MailgunClient endpoint. If not specified, the default is “[https://api.mailgun.net](https://api.mailgun.net)”. |

## Methods {#methods}

| Name | Description |
| --- | --- |
| virtual [Dispose](../../aspose.email.clients.deliveryservice.mailgun/mailgunclient/dispose/)() | Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources. |
| [Send](../../aspose.email.clients.deliveryservice.mailgun/mailgunclient/send/)(MailMessage, List<string>, CancellationToken?) | Sends email synchronously |
| [SendAsync](../../aspose.email.clients.deliveryservice.mailgun/mailgunclient/sendasync/)(MailMessage, List<string>, CancellationToken?) | Sends email asynchronously |

### See Also {#see-also}

* interface [IDeliveryServiceClient](../../aspose.email.clients.deliveryservice/ideliveryserviceclient/)
* namespace [Aspose.Email.Clients.DeliveryService.Mailgun](../../aspose.email.clients.deliveryservice.mailgun/)
* assembly [Aspose.Email](../../)
