---
title: "IEWSClient.ListMessagesByPage"
second_title: "Aspose.Email for .NET API Reference"
description: "IEWSClient method. List the messages in the specified folder"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iewsclient/listmessagesbypage/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iewsclient/listmessagesbypage/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:59:17+00:00"
---
## ListMessagesByPage(string, int) {#listmessagesbypage_4}

List the messages in the specified folder.

```csharp
public ExchangeMessagePageInfo ListMessagesByPage(string folder, int itemsPerPage)
```

| Parameter | Type | Description |
| --- | --- | --- |
| folder | String | A folder to search messages in. |
| itemsPerPage | Int32 | A number of items in page |

### Return Value {#return-value}

[`ExchangeMessageInfoCollection`](../../../aspose.email.clients.exchange/exchangemessageinfocollection/) that contains messages from the specified folder.

### See Also {#see-also}

* class [ExchangeMessagePageInfo](../../../aspose.email.clients.exchange/exchangemessagepageinfo/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesByPage(string, MailQuery, int) {#listmessagesbypage_2}

List the messages in the specified folder.

```csharp
public ExchangeMessagePageInfo ListMessagesByPage(string folder, MailQuery query, int itemsPerPage)
```

| Parameter | Type | Description |
| --- | --- | --- |
| folder | String | A folder to search messages in. |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) that represents search criteria. |
| itemsPerPage | Int32 | A number of items in page |

### Return Value {#return-value-1}

[`ExchangeMessageInfoCollection`](../../../aspose.email.clients.exchange/exchangemessageinfocollection/) that contains messages from the specified folder.

### See Also {#see-also-1}

* class [ExchangeMessagePageInfo](../../../aspose.email.clients.exchange/exchangemessagepageinfo/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesByPage(string, int, int) {#listmessagesbypage_5}

List the messages in the specified folder.

```csharp
public ExchangeMessagePageInfo ListMessagesByPage(string folder, int itemsPerPage, int offset)
```

| Parameter | Type | Description |
| --- | --- | --- |
| folder | String | A folder to search messages in. |
| itemsPerPage | Int32 | A number of items in page |
| offset | Int32 | An offset of next page in view |

### Return Value {#return-value-2}

[`ExchangeMessageInfoCollection`](../../../aspose.email.clients.exchange/exchangemessageinfocollection/) that contains messages from the specified folder.

### See Also {#see-also-2}

* class [ExchangeMessagePageInfo](../../../aspose.email.clients.exchange/exchangemessagepageinfo/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesByPage(string, MailQuery, int, int) {#listmessagesbypage_3}

List the messages in the specified folder.

```csharp
public ExchangeMessagePageInfo ListMessagesByPage(string folder, MailQuery query, int itemsPerPage, 
    int offset)
```

| Parameter | Type | Description |
| --- | --- | --- |
| folder | String | A folder to search messages in. |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) that represents search criteria. |
| itemsPerPage | Int32 | A number of items in page |
| offset | Int32 | An offset of next page in view |

### Return Value {#return-value-3}

[`ExchangeMessageInfoCollection`](../../../aspose.email.clients.exchange/exchangemessageinfocollection/) that contains messages from the specified folder.

### See Also {#see-also-3}

* class [ExchangeMessagePageInfo](../../../aspose.email.clients.exchange/exchangemessagepageinfo/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesByPage(string, int, int, ExchangeListMessagesOptions) {#listmessagesbypage_6}

List the messages in the specified folder.

```csharp
public ExchangeMessagePageInfo ListMessagesByPage(string folder, int itemsPerPage, int pageOffset, 
    ExchangeListMessagesOptions options)
```

| Parameter | Type | Description |
| --- | --- | --- |
| folder | String | A folder to search messages in. |
| itemsPerPage | Int32 | A number of items in page |
| pageOffset | Int32 | An offset of next item in view |
| options | ExchangeListMessagesOptions | Specifies the settings of listing |

### Return Value {#return-value-4}

[`ExchangeMessageInfoCollection`](../../../aspose.email.clients.exchange/exchangemessageinfocollection/) that contains messages from the specified folder.

### See Also {#see-also-4}

* class [ExchangeMessagePageInfo](../../../aspose.email.clients.exchange/exchangemessagepageinfo/)
* enum [ExchangeListMessagesOptions](../../../aspose.email.clients.exchange/exchangelistmessagesoptions/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesByPage(string, PageInfo) {#listmessagesbypage}

List the messages in the specified folder.

```csharp
public ExchangeMessagePageInfo ListMessagesByPage(string folder, PageInfo pageInfo)
```

| Parameter | Type | Description |
| --- | --- | --- |
| folder | String | A folder to search messages in. |
| pageInfo | PageInfo | A page info |

### Return Value {#return-value-5}

[`ExchangeMessageInfoCollection`](../../../aspose.email.clients.exchange/exchangemessageinfocollection/) that contains messages from the specified folder.

### See Also {#see-also-5}

* class [ExchangeMessagePageInfo](../../../aspose.email.clients.exchange/exchangemessagepageinfo/)
* class [PageInfo](../../../aspose.email.clients/pageinfo/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesByPage(string, PageInfo, ExchangeListMessagesOptions) {#listmessagesbypage_1}

List the messages in the specified folder.

```csharp
public ExchangeMessagePageInfo ListMessagesByPage(string folder, PageInfo pageInfo, 
    ExchangeListMessagesOptions options)
```

| Parameter | Type | Description |
| --- | --- | --- |
| folder | String | A folder to search messages in. |
| pageInfo | PageInfo | A page info |
| options | ExchangeListMessagesOptions | Specifies the settings of listing |

### Return Value {#return-value-6}

[`ExchangeMessageInfoCollection`](../../../aspose.email.clients.exchange/exchangemessageinfocollection/) that contains messages from the specified folder.

### See Also {#see-also-6}

* class [ExchangeMessagePageInfo](../../../aspose.email.clients.exchange/exchangemessagepageinfo/)
* class [PageInfo](../../../aspose.email.clients/pageinfo/)
* enum [ExchangeListMessagesOptions](../../../aspose.email.clients.exchange/exchangelistmessagesoptions/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)
