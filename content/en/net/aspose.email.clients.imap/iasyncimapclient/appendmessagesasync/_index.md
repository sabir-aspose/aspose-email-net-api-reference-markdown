---
title: "IAsyncImapClient.AppendMessagesAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "IAsyncImapClient method. Uploads the mail messages to the current folder"
type: docs
url: "/net/aspose.email.clients.imap/iasyncimapclient/appendmessagesasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.imap/iasyncimapclient/appendmessagesasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:12:08+00:00"
---
## IAsyncImapClient.AppendMessagesAsync method {#iasyncimapclientappendmessagesasync-method}

Uploads the mail messages to the current folder

```csharp
public Task<AppendMessagesResult> AppendMessagesAsync(IEnumerable<MailMessage> messages, 
    string folderName = null, IConnection connection = null, CancellationToken token = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IEnumerable`1 | Connection to a server |
| folderName | String | Folder that will receive the mail message |
| messages | IConnection | Enumeration of email messages to be upload |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value}

Task object, with delegate for this operation

### See Also {#see-also}

* class [AppendMessagesResult](../../appendmessagesresult/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)
