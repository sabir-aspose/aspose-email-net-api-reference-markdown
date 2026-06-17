---
title: "ImapClient.FetchAttachment"
second_title: "Aspose.Email for .NET API Reference"
description: "ImapClient method. Fetches the specified attachment"
type: docs
url: "/net/aspose.email.clients.imap/imapclient/fetchattachment/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.imap/imapclient/fetchattachment/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:13:31+00:00"
---
## FetchAttachment(IConnection, int, string) {#fetchattachment}

Fetches the specified attachment

```csharp
public Attachment FetchAttachment(IConnection connection, int sequenceNumber, string attachmentName)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| sequenceNumber | Int32 | The sequence number of a message |
| attachmentName | String | A name of attachment |

### Return Value {#return-value}

[`Attachment`](../../../aspose.email/attachment/) that represents attachment

### See Also {#see-also}

* class [Attachment](../../../aspose.email/attachment/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## FetchAttachment(int, string) {#fetchattachment_1}

Fetches the specified attachment

```csharp
public Attachment FetchAttachment(int sequenceNumber, string attachmentName)
```

| Parameter | Type | Description |
| --- | --- | --- |
| sequenceNumber | Int32 | The sequence number of a message |
| attachmentName | String | A name of attachment |

### Return Value {#return-value-1}

[`Attachment`](../../../aspose.email/attachment/) that represents attachment

### See Also {#see-also-1}

* class [Attachment](../../../aspose.email/attachment/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)
