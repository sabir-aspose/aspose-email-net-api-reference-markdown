---
title: "IAsyncEwsClient.CreateTaskAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "IAsyncEwsClient method. Creates the given task in the specified folder"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iasyncewsclient/createtaskasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iasyncewsclient/createtaskasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:56:59+00:00"
---
## IAsyncEwsClient.CreateTaskAsync method {#iasyncewsclientcreatetaskasync-method}

Creates the given task in the specified folder.

```csharp
public Task<string> CreateTaskAsync(ExchangeTask task, string folder = null, 
    CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| task | ExchangeTask | A task to create. |
| folder | String | A folder where task should be created. The folder [`TasksUri`](../../../aspose.email.clients.exchange/exchangemailboxinfo/tasksuri/) is used by default. |
| cancellationToken | CancellationToken | The cancellation token. |

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *task* is `null`. |

### See Also {#see-also}

* class [ExchangeTask](../../exchangetask/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)
