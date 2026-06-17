---
title: "IEWSClient.ResolveContacts"
second_title: "Aspose.Email for .NET API Reference"
description: "IEWSClient method. Resolves ambiguous mailbox display names. Note the maximum count of returned contacts is 100. This is a restriction of used exchange command"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iewsclient/resolvecontacts/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iewsclient/resolvecontacts/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:59:44+00:00"
---
## ResolveContacts(string) {#resolvecontacts}

Resolves ambiguous mailbox display names. Note: the maximum count of returned contacts is 100. This is a restriction of used exchange command.

```csharp
public Contact[] ResolveContacts(string unresolvedEntry)
```

| Parameter | Type | Description |
| --- | --- | --- |
| unresolvedEntry | String | A name of contact to resolve. |

### Return Value {#return-value}

An array of [`Contact`](../../../aspose.email.personalinfo/contact/) objects.

### See Also {#see-also}

* class [Contact](../../../aspose.email.personalinfo/contact/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## ResolveContacts(string, ExchangeListContactsOptions) {#resolvecontacts_1}

Resolves ambiguous e-mail addresses and display names Note: the maximum count of returned contacts is 100. This is a restriction of used EWS operation.

```csharp
public Contact[] ResolveContacts(string unresolvedEntry, ExchangeListContactsOptions options)
```

| Parameter | Type | Description |
| --- | --- | --- |
| unresolvedEntry | String | A name of contact to resolve |
| options | ExchangeListContactsOptions | Enumerates the list contacts options |

### Return Value {#return-value-1}

Contacts that represents contacts information

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *unresolvedEntry* is `null` or `empty` |

### See Also {#see-also-1}

* class [Contact](../../../aspose.email.personalinfo/contact/)
* enum [ExchangeListContactsOptions](../../exchangelistcontactsoptions/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)
