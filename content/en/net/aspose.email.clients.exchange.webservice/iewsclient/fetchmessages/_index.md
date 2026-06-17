---
title: "IEWSClient.FetchMessages"
second_title: "Aspose.Email for .NET API Reference"
description: "IEWSClient method. Fetches the speciifed messages"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iewsclient/fetchmessages/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iewsclient/fetchmessages/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:58:43+00:00"
---
## FetchMessages(IEnumerable<string>, IEnumerable<PropertyDescriptor>) {#fetchmessages_2}

Fetches the speciifed messages

```csharp
public MailMessageCollection FetchMessages(IEnumerable<string> uris, 
    IEnumerable<PropertyDescriptor> extendedProperties)
```

| Parameter | Type | Description |
| --- | --- | --- |
| uris | IEnumerable`1 | A StringCollection containing message uris to be retrieved |
| extendedProperties | IEnumerable`1 | An enumeration of extended properties |

### Return Value {#return-value}

A [`MailMessageCollection`](../../../aspose.email/mailmessagecollection/) containing fetched messages

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *uris* is `null` |

### See Also {#see-also}

* class [MailMessageCollection](../../../aspose.email/mailmessagecollection/)
* class [PropertyDescriptor](../../../aspose.email.mapi/propertydescriptor/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## FetchMessages(IEnumerable<string>) {#fetchmessages_1}

Fetches the speciifed messages

```csharp
public MailMessageCollection FetchMessages(IEnumerable<string> uris)
```

| Parameter | Type | Description |
| --- | --- | --- |
| uris | IEnumerable`1 | A StringCollection containing message uris to be retrieved |

### Return Value {#return-value-1}

A [`MailMessageCollection`](../../../aspose.email/mailmessagecollection/) containing fetched messages

### Exceptions {#exceptions-1}

| exception | condition |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *uris* is `null` |

### See Also {#see-also-1}

* class [MailMessageCollection](../../../aspose.email/mailmessagecollection/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## FetchMessages(IEnumerable<ExchangeMessageInfo>) {#fetchmessages}

Fetches the speciifed messages

```csharp
public MailMessageCollection FetchMessages(IEnumerable<ExchangeMessageInfo> messageInfos)
```

| Parameter | Type | Description |
| --- | --- | --- |
| messageInfos | IEnumerable`1 | A IEnumerable<ExchangeMessageInfo> “/> of messages to be retrieved |

### Return Value {#return-value-2}

A [`MailMessageCollection`](../../../aspose.email/mailmessagecollection/) containing fetched messages

### Exceptions {#exceptions-2}

| exception | condition |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *messageInfos* is `null` |

### See Also {#see-also-2}

* class [MailMessageCollection](../../../aspose.email/mailmessagecollection/)
* class [ExchangeMessageInfo](../../../aspose.email.clients.exchange/exchangemessageinfo/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## FetchMessages(StringCollection) {#fetchmessages_3}

Fetches the speciifed messages

```csharp
public MailMessageCollection FetchMessages(StringCollection messageUris)
```

| Parameter | Type | Description |
| --- | --- | --- |
| messageUris | StringCollection | A StringCollection containing message uris to be retrieved |

### Return Value {#return-value-3}

A [`MailMessageCollection`](../../../aspose.email/mailmessagecollection/) containing fetched messages

### Exceptions {#exceptions-3}

| exception | condition |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *messageUris* is `null` |

### See Also {#see-also-3}

* class [MailMessageCollection](../../../aspose.email/mailmessagecollection/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)
