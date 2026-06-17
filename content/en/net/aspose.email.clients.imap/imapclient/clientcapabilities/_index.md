---
title: "ImapClient.ClientCapabilities"
second_title: "Aspose.Email for .NET API Reference"
description: "ImapClient method. Notifies server which extensions are supported by client. Please note this operation works only in case if server supports RFC5161 See more https//tools.ietf.org/html/rfc5161"
type: docs
url: "/net/aspose.email.clients.imap/imapclient/clientcapabilities/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.imap/imapclient/clientcapabilities/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:13:02+00:00"
---
## ClientCapabilities(params string[]) {#clientcapabilities_1}

Notifies server which extensions are supported by client. Please note, this operation works only in case if server supports RFC5161 See more [https://tools.ietf.org/html/rfc5161](https://tools.ietf.org/html/rfc5161)

```csharp
public string[] ClientCapabilities(params string[] capabilityNames)
```

| Parameter | Type | Description |
| --- | --- | --- |
| capabilityNames | String[] | Array of capabilities which are supported by client |

### Return Value {#return-value}

Returns array with capabilities which are supported by a server.

### See Also {#see-also}

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ClientCapabilities(IConnection, params string[]) {#clientcapabilities}

Notifies server which extensions are supported by client. Please note, this operation works only in case if server supports RFC5161 See more [https://tools.ietf.org/html/rfc5161](https://tools.ietf.org/html/rfc5161)

```csharp
public string[] ClientCapabilities(IConnection connection, params string[] capabilityNames)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| capabilityNames | String[] | Array of capabilities which are supported by client |

### Return Value {#return-value-1}

Returns array with capabilities which are supported by a server.

### See Also {#see-also-1}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)
