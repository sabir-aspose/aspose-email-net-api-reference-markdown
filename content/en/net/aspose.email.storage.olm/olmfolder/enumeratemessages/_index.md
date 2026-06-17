---
title: "OlmFolder.EnumerateMessages"
second_title: "Aspose.Email for .NET API Reference"
description: "OlmFolder method. Exposes the enumerator which supports an iteration of messages in folder"
type: docs
url: "/net/aspose.email.storage.olm/olmfolder/enumeratemessages/"
source_url: "https://reference.aspose.com/email/net/aspose.email.storage.olm/olmfolder/enumeratemessages/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:44:43+00:00"
---
## EnumerateMessages() {#enumeratemessages}

Exposes the enumerator, which supports an iteration of messages in folder.

```csharp
public IEnumerable<OlmMessageInfo> EnumerateMessages()
```

### Return Value {#return-value}

IEnumerable, that represents an enumerator that iterates through a messages in folder.

### See Also {#see-also}

* class [OlmMessageInfo](../../olmmessageinfo/)
* class [OlmFolder](../)
* namespace [Aspose.Email.Storage.Olm](../../olmfolder/)
* assembly [Aspose.Email](../../../)

---

## EnumerateMessages(int, int) {#enumeratemessages_2}

Exposes the enumerator, which supports an iteration of messages in folder.

```csharp
public IEnumerable<OlmMessageInfo> EnumerateMessages(int startIndex, int count)
```

| Parameter | Type | Description |
| --- | --- | --- |
| startIndex | Int32 | The start message index. |
| count | Int32 | The number of messages that will be retrieved. |

### Return Value {#return-value-1}

IEnumerable, that represents an enumerator that iterates through a messages in folder.

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| ArgumentOutOfRangeException | throws, if startIndex less than 0. |
| ArgumentOutOfRangeException | throws, if startIndex more or equal to total message count that folder contains. |

## Remarks {#remarks}

If “count” param is less than 0 or more than remained message count then remained message count will be returned.

### See Also {#see-also-1}

* class [OlmMessageInfo](../../olmmessageinfo/)
* class [OlmFolder](../)
* namespace [Aspose.Email.Storage.Olm](../../olmfolder/)
* assembly [Aspose.Email](../../../)

---

## EnumerateMessages(MailQuery) {#enumeratemessages_1}

Exposes the enumerator, which supports an iteration of messages in folder.

```csharp
public IEnumerable<OlmMessageInfo> EnumerateMessages(MailQuery query)
```

| Parameter | Type | Description |
| --- | --- | --- |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) that represents search query. |

### Return Value {#return-value-2}

IEnumerable, that represents an enumerator that iterates through a messages in folder.

### See Also {#see-also-2}

* class [OlmMessageInfo](../../olmmessageinfo/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [OlmFolder](../)
* namespace [Aspose.Email.Storage.Olm](../../olmfolder/)
* assembly [Aspose.Email](../../../)
