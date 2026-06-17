---
title: "IAsyncImapClient.StartMonitoringAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "IAsyncImapClient method. Starts monitoring of message changes for specified folder"
type: docs
url: "/net/aspose.email.clients.imap/iasyncimapclient/startmonitoringasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.imap/iasyncimapclient/startmonitoringasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:12:38+00:00"
---
## IAsyncImapClient.StartMonitoringAsync method {#iasyncimapclientstartmonitoringasync-method}

Starts monitoring of message changes for specified folder.

```csharp
public Task StartMonitoringAsync(ImapMonitoringEventHandler callback, 
    ImapMonitoringErrorEventHandler errorCallback, string folderName = "Inbox")
```

| Parameter | Type | Description |
| --- | --- | --- |
| callback | ImapMonitoringEventHandler | The callback function for monitoring operation. |
| errorCallback | ImapMonitoringErrorEventHandler | The callback function for monitoring error handling. Monitoring of specified folder is stopped when this callback is called. The callback also provides a state holder so folder monitoring could be resumed using [`ResumeMonitoringAsync`](../../imapclient/resumemonitoringasync/) method. |
| folderName | String | The folder for monitoring operation. |

### See Also {#see-also}

* delegate [ImapMonitoringEventHandler](../../imapmonitoringeventhandler/)
* delegate [ImapMonitoringErrorEventHandler](../../imapmonitoringerroreventhandler/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)
