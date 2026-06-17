---
title: "IAsyncEwsClient.ListTasksAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "IAsyncEwsClient method. Retrieves lists of exchange tasks"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iasyncewsclient/listtasksasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iasyncewsclient/listtasksasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:57:30+00:00"
---
## IAsyncEwsClient.ListTasksAsync method {#iasyncewsclientlisttasksasync-method}

Retrieves lists of exchange tasks.

```csharp
public Task<TaskCollection> ListTasksAsync(string folder = null, int maxNumberOfItems = 0, 
    MailQuery query = null, bool recursive = false, CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| folder | String | Tasks folder |
| maxNumberOfItems | Int32 | Maximum number of items |
| query | MailQuery | Mail query |
| recursive | Boolean | Retrieve tasks recursively |
| cancellationToken | CancellationToken | The cancellation token. |

### Return Value {#return-value}

Tasks collection

### See Also {#see-also}

* class [TaskCollection](../../../aspose.email.calendar/taskcollection/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)
