---
title: "IAsyncEwsClient.ListMessagesAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "IAsyncEwsClient method. List the messages in the specified folder"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iasyncewsclient/listmessagesasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iasyncewsclient/listmessagesasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:57:26+00:00"
---
## ListMessagesAsync(string, string, int, MailQuery, bool, IEnumerable<PropertyDescriptor>, CancellationToken) {#listmessagesasync_1}

List the messages in the specified folder.

```csharp
public Task<ExchangeMessageInfoCollection> ListMessagesAsync(string folder, string mailbox = null, 
    int maxNumberOfMessages = 0, MailQuery query = null, bool recursive = false, 
    IEnumerable<PropertyDescriptor> extendedProperties = null, 
    CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| folder | String | A folder to search messages in. |
| mailbox | String | The mailbox that is used to initialize the folder id class. |
| maxNumberOfMessages | Int32 | Maximum number of messages. |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) that represents message search criteria. |
| recursive | Boolean | Indicates whether recursive listing or not. |
| extendedProperties | IEnumerable`1 | Extended properties of retrieved messages |
| cancellationToken | CancellationToken | The cancellation token. |

### Return Value {#return-value}

[`ExchangeMessageInfoCollection`](../../../aspose.email.clients.exchange/exchangemessageinfocollection/) that contains messages from the specified folder.

### See Also {#see-also}

* class [ExchangeMessageInfoCollection](../../../aspose.email.clients.exchange/exchangemessageinfocollection/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [PropertyDescriptor](../../../aspose.email.mapi/propertydescriptor/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(IEnumerable<string>, CancellationToken) {#listmessagesasync}

List the messages in the specified folder.

```csharp
public Task<ExchangeMessageInfoCollection> ListMessagesAsync(IEnumerable<string> ids, 
    CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| ids | IEnumerable`1 | Enumeration of message ids |
| cancellationToken | CancellationToken | The cancellation token. |

### Return Value {#return-value-1}

[`ExchangeMessageInfoCollection`](../../../aspose.email.clients.exchange/exchangemessageinfocollection/) that contains messages with.

### See Also {#see-also-1}

* class [ExchangeMessageInfoCollection](../../../aspose.email.clients.exchange/exchangemessageinfocollection/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)
