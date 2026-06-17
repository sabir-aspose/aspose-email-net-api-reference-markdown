---
title: "IEWSClient.CreateTask"
second_title: "Aspose.Email for .NET API Reference"
description: "IEWSClient method. Creates the given task in the default task folder"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iewsclient/createtask/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iewsclient/createtask/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:58:14+00:00"
---
## CreateTask(ExchangeTask) {#createtask}

Creates the given task in the default task folder.

```csharp
public string CreateTask(ExchangeTask task)
```

| Parameter | Type | Description |
| --- | --- | --- |
| task | ExchangeTask | A task to create. |

### Return Value {#return-value}

A task uri

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *task* is `null`. |

### See Also {#see-also}

* class [ExchangeTask](../../exchangetask/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## CreateTask(string, ExchangeTask) {#createtask_1}

Creates the given task in the specified folder.

```csharp
public string CreateTask(string folder, ExchangeTask task)
```

| Parameter | Type | Description |
| --- | --- | --- |
| folder | String | A folder where task should be created. |
| task | ExchangeTask | A task to create. |

### Return Value {#return-value-1}

A task uri

### Exceptions {#exceptions-1}

| exception | condition |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *folder* is `null` or `empty`. |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *task* is `null`. |

### See Also {#see-also-1}

* class [ExchangeTask](../../exchangetask/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)
