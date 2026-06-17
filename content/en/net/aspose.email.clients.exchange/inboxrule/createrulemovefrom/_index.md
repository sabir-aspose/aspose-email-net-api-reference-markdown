---
title: "InboxRule.CreateRuleMoveFrom"
second_title: "Aspose.Email for .NET API Reference"
description: "InboxRule method. Creates inbox rule that moves messages from specified senders into the specified folder"
type: docs
url: "/net/aspose.email.clients.exchange/inboxrule/createrulemovefrom/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange/inboxrule/createrulemovefrom/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:04:33+00:00"
---
## InboxRule.CreateRuleMoveFrom method {#inboxrulecreaterulemovefrom-method}

Creates inbox rule that moves messages from specified senders into the specified folder

```csharp
public static InboxRule CreateRuleMoveFrom(MailAddress from, string destinationFolderId)
```

| Parameter | Type | Description |
| --- | --- | --- |
| from | MailAddress | A [`EmailAddress`](../../../aspose.email.personalinfo/emailaddress/) of sender |
| destinationFolderId | String | An id of folder in which messages will be moved |

### Return Value {#return-value}

A created [`InboxRule`](../)

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *from* is `null` |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *destinationFolderId* is `null` or `empty` |

### See Also {#see-also}

* class [MailAddress](../../../aspose.email/mailaddress/)
* class [InboxRule](../)
* namespace [Aspose.Email.Clients.Exchange](../../inboxrule/)
* assembly [Aspose.Email](../../../)
