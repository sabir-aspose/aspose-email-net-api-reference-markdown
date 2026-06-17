---
title: "ImapClient.ListMessagesByPageAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "ImapClient method. Gets the list of messages"
type: docs
url: "/net/aspose.email.clients.imap/imapclient/listmessagesbypageasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.imap/imapclient/listmessagesbypageasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:13:59+00:00"
---
## ListMessagesByPageAsync(int, int, PageSettings) {#listmessagesbypageasync_2}

Gets the list of messages

```csharp
public Task<ImapPageInfo> ListMessagesByPageAsync(int itemsPerPage, int pageOffset, 
    PageSettings settings)
```

| Parameter | Type | Description |
| --- | --- | --- |
| itemsPerPage | Int32 | A number of items in page |
| pageOffset | Int32 | An offset of next page in view |
| settings | PageSettings | The settings. |

### Return Value {#return-value}

Task object, with delegate for this operation

### See Also {#see-also}

* class [ImapPageInfo](../../imappageinfo/)
* class [PageSettings](../../pagesettings/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesByPageAsync(MailQuery, PageInfo, PageSettings) {#listmessagesbypageasync}

Gets the list of messages

```csharp
public Task<ImapPageInfo> ListMessagesByPageAsync(MailQuery query, PageInfo pageInfo, 
    PageSettings settings)
```

| Parameter | Type | Description |
| --- | --- | --- |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) that represents search query. |
| pageInfo | PageInfo | The next page to retrieve. |
| settings | PageSettings | The settings. |

### Return Value {#return-value-1}

Task object, with delegate for this operation

### See Also {#see-also-1}

* class [ImapPageInfo](../../imappageinfo/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [PageInfo](../../../aspose.email.clients/pageinfo/)
* class [PageSettings](../../pagesettings/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesByPageAsync(int, int, PageSettings, CancellationToken) {#listmessagesbypageasync_3}

Gets the list of messages

```csharp
public Task<ImapPageInfo> ListMessagesByPageAsync(int itemsPerPage, int pageOffset, 
    PageSettings settings, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| itemsPerPage | Int32 | A number of items in page |
| pageOffset | Int32 | An offset of next page in view |
| settings | PageSettings | The settings. |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-2}

Task object, with delegate for this operation

### See Also {#see-also-2}

* class [ImapPageInfo](../../imappageinfo/)
* class [PageSettings](../../pagesettings/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesByPageAsync(MailQuery, PageInfo, PageSettings, CancellationToken) {#listmessagesbypageasync_1}

Gets the list of messages

```csharp
public Task<ImapPageInfo> ListMessagesByPageAsync(MailQuery query, PageInfo pageInfo, 
    PageSettings settings, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) that represents search query. |
| pageInfo | PageInfo | The next page to retrieve. |
| settings | PageSettings | The settings. |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value {#return-value-3}

Task object, with delegate for this operation

### See Also {#see-also-3}

* class [ImapPageInfo](../../imappageinfo/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [PageInfo](../../../aspose.email.clients/pageinfo/)
* class [PageSettings](../../pagesettings/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)
