---
title: "IEWSClient.FetchMessage"
second_title: "Aspose.Email for .NET API Reference"
description: "IEWSClient method. Fetches the message"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iewsclient/fetchmessage/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iewsclient/fetchmessage/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:58:42+00:00"
---
## FetchMessage(string) {#fetchmessage}

Fetches the message.

```csharp
public MailMessage FetchMessage(string messageUri)
```

| Parameter | Type | Description |
| --- | --- | --- |
| messageUri | String | The message URI. |

### Return Value {#return-value}

Returns a message

### See Also {#see-also}

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## FetchMessage(string, IEnumerable<PropertyDescriptor>) {#fetchmessage_1}

Fetches the message from server

```csharp
public MailMessage FetchMessage(string messageUri, 
    IEnumerable<PropertyDescriptor> extendedProperties)
```

| Parameter | Type | Description |
| --- | --- | --- |
| messageUri | String | The URI of the message |
| extendedProperties | IEnumerable`1 | An enumeration of extended properties |

### Return Value {#return-value-1}

[`MailMessage`](../../../aspose.email/mailmessage/) that represents e-mail message, if custom properties have been found and set you can access them using [`Headers`](../../../aspose.email/mailmessage/headers/) collection.

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *messageUri* is `null` or `empty` |
| [ExchangeException](../../../aspose.email/exchangeexception/) | Message can not be fetched |

### See Also {#see-also-1}

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [PropertyDescriptor](../../../aspose.email.mapi/propertydescriptor/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)
