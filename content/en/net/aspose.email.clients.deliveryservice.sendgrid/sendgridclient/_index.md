---
title: "Class SendGridClient"
second_title: "Aspose.Email for .NET API Reference"
description: "Aspose.Email.Clients.DeliveryService.SendGrid.SendGridClient class. Represents the SendGrid client"
type: docs
url: "/net/aspose.email.clients.deliveryservice.sendgrid/sendgridclient/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.deliveryservice.sendgrid/sendgridclient/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:53:21+00:00"
---
## SendGridClient class {#sendgridclient-class}

Represents the SendGrid client

```csharp
public class SendGridClient : IDeliveryServiceClient
```

## Constructors {#constructors}

| Name | Description |
| --- | --- |
| [SendGridClient](sendgridclient/)(string, bool, SendGridRegion) | Initializes a new instance of the `SendGridClient` class |

## Properties {#properties}

| Name | Description |
| --- | --- |
| [EndPoint](../../aspose.email.clients.deliveryservice.sendgrid/sendgridclient/endpoint/) { get; set; } | Gets or sets SendGridClient endpoint. If not specified, the default is “[https://api.sendgrid.com](https://api.sendgrid.com)”. |

## Methods {#methods}

| Name | Description |
| --- | --- |
| virtual [Dispose](../../aspose.email.clients.deliveryservice.sendgrid/sendgridclient/dispose/)() | Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources. |
| [Send](../../aspose.email.clients.deliveryservice.sendgrid/sendgridclient/send/)(MailMessage, List<string>, CancellationToken?) | Sends email synchronously |
| [SendAsync](../../aspose.email.clients.deliveryservice.sendgrid/sendgridclient/sendasync/)(MailMessage, List<string>, CancellationToken?) | Sends email asynchronously |

### See Also {#see-also}

* interface [IDeliveryServiceClient](../../aspose.email.clients.deliveryservice/ideliveryserviceclient/)
* namespace [Aspose.Email.Clients.DeliveryService.SendGrid](../../aspose.email.clients.deliveryservice.sendgrid/)
* assembly [Aspose.Email](../../)
