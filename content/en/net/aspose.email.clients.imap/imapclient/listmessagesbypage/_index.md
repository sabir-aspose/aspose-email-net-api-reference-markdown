---
title: "ImapClient.ListMessagesByPage"
second_title: "Aspose.Email for .NET API Reference"
description: "ImapClient method. Gets the list of messages"
type: docs
url: "/net/aspose.email.clients.imap/imapclient/listmessagesbypage/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.imap/imapclient/listmessagesbypage/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:13:58+00:00"
---
## ListMessagesByPage(int, PageSettings) {#listmessagesbypage_2}

Gets the list of messages

```csharp
public ImapPageInfo ListMessagesByPage(int itemsPerPage, PageSettings settings)
```

| Parameter | Type | Description |
| --- | --- | --- |
| itemsPerPage | Int32 | A number of items in page |
| settings | PageSettings | The settings. |

### Return Value {#return-value}

IAsyncResult that represents the status of an asynchronous operation.

### See Also {#see-also}

* class [ImapPageInfo](../../imappageinfo/)
* class [PageSettings](../../pagesettings/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesByPage(int, int, PageSettings) {#listmessagesbypage_3}

Gets the list of messages

```csharp
public ImapPageInfo ListMessagesByPage(int itemsPerPage, int pageOffset, PageSettings settings)
```

| Parameter | Type | Description |
| --- | --- | --- |
| itemsPerPage | Int32 | A number of items in page |
| pageOffset | Int32 | An offset of next page in view |
| settings | PageSettings | The settings. |

### Return Value {#return-value-1}

IAsyncResult that represents the status of an asynchronous operation.

### See Also {#see-also-1}

* class [ImapPageInfo](../../imappageinfo/)
* class [PageSettings](../../pagesettings/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesByPage(PageInfo, PageSettings) {#listmessagesbypage}

Gets the list of messages

```csharp
public ImapPageInfo ListMessagesByPage(PageInfo pageInfo, PageSettings settings)
```

| Parameter | Type | Description |
| --- | --- | --- |
| pageInfo | PageInfo | The next page to retrieve. |
| settings | PageSettings | The settings. |

### Return Value {#return-value-2}

IAsyncResult that represents the status of an asynchronous operation.

### See Also {#see-also-2}

* class [ImapPageInfo](../../imappageinfo/)
* class [PageInfo](../../../aspose.email.clients/pageinfo/)
* class [PageSettings](../../pagesettings/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesByPage(MailQuery, PageInfo, PageSettings) {#listmessagesbypage_1}

Gets the list of messages

```csharp
public ImapPageInfo ListMessagesByPage(MailQuery query, PageInfo pageInfo, PageSettings settings)
```

| Parameter | Type | Description |
| --- | --- | --- |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) that represents search query. |
| pageInfo | PageInfo | The next page to retrieve. |
| settings | PageSettings | The settings. |

### Return Value {#return-value-3}

IAsyncResult that represents the status of an asynchronous operation.

### See Also {#see-also-3}

* class [ImapPageInfo](../../imappageinfo/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [PageInfo](../../../aspose.email.clients/pageinfo/)
* class [PageSettings](../../pagesettings/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)
