---
title: "IEWSClient.FindPeople"
second_title: "Aspose.Email for .NET API Reference"
description: "IEWSClient method. Find contacts located in the global address list GAL on server"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iewsclient/findpeople/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iewsclient/findpeople/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:58:46+00:00"
---
## FindPeople(string, int) {#findpeople_1}

Find contacts located in the global address list (GAL) on server.

```csharp
public Contact[] FindPeople(string queryString, int maxNumberOfItems)
```

| Parameter | Type | Description |
| --- | --- | --- |
| queryString | String | Represents contact search criteria. |
| maxNumberOfItems | Int32 | Maximum number of items. |

### Return Value {#return-value}

An array of [`Contact`](../../../aspose.email.personalinfo/contact/) that represents contact information

### See Also {#see-also}

* class [Contact](../../../aspose.email.personalinfo/contact/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## FindPeople(string, MailQuery, int) {#findpeople}

Find contacts located in the specified user’s personal mailbox on server.

```csharp
public Contact[] FindPeople(string folderUri, MailQuery query, int maxNumberOfItems)
```

| Parameter | Type | Description |
| --- | --- | --- |
| folderUri | String | The URI of folder. |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) that represents contact search criteria. |
| maxNumberOfItems | Int32 | Maximum number of items. |

### Return Value {#return-value-1}

An array of [`Contact`](../../../aspose.email.personalinfo/contact/) that represents contact information

### See Also {#see-also-1}

* class [Contact](../../../aspose.email.personalinfo/contact/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)
