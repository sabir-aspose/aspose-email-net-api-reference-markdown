---
title: "IAsyncEwsClient.FetchTaskAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "IAsyncEwsClient method. Fetches the specified task"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iasyncewsclient/fetchtaskasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iasyncewsclient/fetchtaskasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:57:11+00:00"
---
## IAsyncEwsClient.FetchTaskAsync method {#iasyncewsclientfetchtaskasync-method}

Fetches the specified task.

```csharp
public Task<ExchangeTask> FetchTaskAsync(string taskUri, 
    CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| taskUri | String | A task uri. |
| cancellationToken | CancellationToken | The cancellation token. |

### Return Value {#return-value}

A fetched [`ExchangeTask`](../../exchangetask/)

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *taskUri* is `null` or `empty`. |

### See Also {#see-also}

* class [ExchangeTask](../../exchangetask/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)
