---
title: "InboxRule.CreateRuleMoveContaining"
second_title: "Aspose.Email for .NET API Reference"
description: "InboxRule method. Creates inbox rule that moves messages containing the specified strings in either the body or the subject into the specified folder"
type: docs
url: "/net/aspose.email.clients.exchange/inboxrule/createrulemovecontaining/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange/inboxrule/createrulemovecontaining/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:04:32+00:00"
---
## InboxRule.CreateRuleMoveContaining method {#inboxrulecreaterulemovecontaining-method}

Creates inbox rule that moves messages containing the specified strings in either the body or the subject into the specified folder

```csharp
public static InboxRule CreateRuleMoveContaining(string[] filter, string destinationFolderId)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filter | String[] | A strings to search |
| destinationFolderId | String | An id of folder in which messages will be moved |

### Return Value {#return-value}

A created [`InboxRule`](../)

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *filter* is `null` or `empty` |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *destinationFolderId* is `null` or `empty` |

### See Also {#see-also}

* class [InboxRule](../)
* namespace [Aspose.Email.Clients.Exchange](../../inboxrule/)
* assembly [Aspose.Email](../../../)
