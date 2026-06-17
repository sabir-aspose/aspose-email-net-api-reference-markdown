---
title: "ImapClient.SetQuotaAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "ImapClient method. Sets quota information"
type: docs
url: "/net/aspose.email.clients.imap/imapclient/setquotaasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.imap/imapclient/setquotaasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:14:27+00:00"
---
## SetQuotaAsync(IConnection, string, string, int) {#setquotaasync}

Sets quota information

```csharp
public Task<ImapQuota[]> SetQuotaAsync(IConnection connection, string quotaRootName, 
    string resourceName, int resourceLimit)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| quotaRootName | String | quota root name |
| resourceName | String | resource name |
| resourceLimit | Int32 | resource limit |

### Return Value {#return-value}

Task object, with delegate for this operation

### See Also {#see-also}

* class [ImapQuota](../../imapquota/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## SetQuotaAsync(string, string, int) {#setquotaasync_2}

Sets quota information

```csharp
public Task<ImapQuota[]> SetQuotaAsync(string quotaRootName, string resourceName, int resourceLimit)
```

| Parameter | Type | Description |
| --- | --- | --- |
| quotaRootName | String | quota root name |
| resourceName | String | resource name |
| resourceLimit | Int32 | resource limit |

### Return Value {#return-value-1}

Task object, with delegate for this operation

### See Also {#see-also-1}

* class [ImapQuota](../../imapquota/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## SetQuotaAsync(IConnection, string, string, int, CancellationToken) {#setquotaasync_1}

Sets quota information

```csharp
public Task<ImapQuota[]> SetQuotaAsync(IConnection connection, string quotaRootName, 
    string resourceName, int resourceLimit, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| quotaRootName | String | quota root name |
| resourceName | String | resource name |
| resourceLimit | Int32 | resource limit |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-2}

Task object, with delegate for this operation

### See Also {#see-also-2}

* class [ImapQuota](../../imapquota/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## SetQuotaAsync(string, string, int, CancellationToken) {#setquotaasync_3}

Sets quota information

```csharp
public Task<ImapQuota[]> SetQuotaAsync(string quotaRootName, string resourceName, 
    int resourceLimit, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| quotaRootName | String | quota root name |
| resourceName | String | resource name |
| resourceLimit | Int32 | resource limit |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-3}

Task object, with delegate for this operation

### See Also {#see-also-3}

* class [ImapQuota](../../imapquota/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)
