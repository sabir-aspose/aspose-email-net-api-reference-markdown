---
title: "ImapClient.StartMonitoring"
second_title: "Aspose.Email for .NET API Reference"
description: "ImapClient method. Starts monitoring of message changes for specified folder"
type: docs
url: "/net/aspose.email.clients.imap/imapclient/startmonitoring/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.imap/imapclient/startmonitoring/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:14:31+00:00"
---
## ImapClient.StartMonitoring method {#imapclientstartmonitoring-method}

Starts monitoring of message changes for specified folder.

```csharp
public void StartMonitoring(ImapMonitoringEventHandler callback, 
    ImapMonitoringErrorEventHandler errorCallback, string folderName = "Inbox")
```

| Parameter | Type | Description |
| --- | --- | --- |
| callback | ImapMonitoringEventHandler | The callback function for monitoring operation. |
| errorCallback | ImapMonitoringErrorEventHandler | The callback function for monitoring error handling. Monitoring of specified folder is stopped when this callback is called. The callback also provides a state holder so folder monitoring could be resumed using [`ResumeMonitoring`](../resumemonitoring/) method. |
| folderName | String | The folder for monitoring operation. |

### See Also {#see-also}

* delegate [ImapMonitoringEventHandler](../../imapmonitoringeventhandler/)
* delegate [ImapMonitoringErrorEventHandler](../../imapmonitoringerroreventhandler/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)
