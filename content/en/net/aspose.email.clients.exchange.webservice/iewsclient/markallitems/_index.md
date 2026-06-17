---
title: "IEWSClient.MarkAllItems"
second_title: "Aspose.Email for .NET API Reference"
description: "IEWSClient method. Marks all items in specified folders"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iewsclient/markallitems/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iewsclient/markallitems/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:59:25+00:00"
---
## MarkAllItems(bool, params string[]) {#markallitems_2}

Marks all items in specified folders.

```csharp
public void MarkAllItems(bool read, params string[] folderIds)
```

| Parameter | Type | Description |
| --- | --- | --- |
| read | Boolean | Sets the read/unread state to messages in specified folder. True to mark messages in the folder as read. False to mark messages as unread. |
| folderIds | String[] | List of folder uri for processing. |

### See Also {#see-also}

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## MarkAllItems(bool, bool, params string[]) {#markallitems_1}

Marks all items in specified folders.

```csharp
public void MarkAllItems(bool read, bool suppressReadReceipts, params string[] folderIds)
```

| Parameter | Type | Description |
| --- | --- | --- |
| read | Boolean | Sets the read/unread state to messages in specified folder. True to mark messages in the folder as read. False to mark messages as unread. |
| suppressReadReceipts | Boolean | True to suppress sending read receipts for messages; otherwise, false. |
| folderIds | String[] | List of folder uri for processing. |

### See Also {#see-also-1}

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## MarkAllItems(bool, bool, IEnumerable<string>) {#markallitems}

Marks all items in specified folders.

```csharp
public void MarkAllItems(bool read, bool suppressReadReceipts, IEnumerable<string> folderIds)
```

| Parameter | Type | Description |
| --- | --- | --- |
| read | Boolean | Sets the read/unread state to messages in specified folder. True to mark messages in the folder as read. False to mark messages as unread. |
| suppressReadReceipts | Boolean | True to suppress sending read receipts for messages; otherwise, false. |
| folderIds | IEnumerable`1 | List of folder uri for processing. |

### See Also {#see-also-2}

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)
