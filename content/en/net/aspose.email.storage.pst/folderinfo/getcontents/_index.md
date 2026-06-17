---
title: "FolderInfo.GetContents"
second_title: "Aspose.Email for .NET API Reference"
description: "FolderInfo method. Get collection of messages"
type: docs
url: "/net/aspose.email.storage.pst/folderinfo/getcontents/"
source_url: "https://reference.aspose.com/email/net/aspose.email.storage.pst/folderinfo/getcontents/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:45:50+00:00"
---
## GetContents(bool) {#getcontents_4}

Get collection of messages.

```csharp
public MessageInfoCollection GetContents(bool tryToReadCorruptedContents)
```

| Parameter | Type | Description |
| --- | --- | --- |
| tryToReadCorruptedContents | Boolean | If the value of this parameter is true, the method will try to read the content even if the file is corrupted. This value can be used if the GetContents() method throws an exception about the file corruption. If the value of this parameter is false, the method works in the same way as GetContents() method without parameters. |

### Return Value {#return-value}

Collection of MessageInfo.

### See Also {#see-also}

* class [MessageInfoCollection](../../messageinfocollection/)
* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)

---

## GetContents() {#getcontents}

Get collection of messages.

```csharp
public MessageInfoCollection GetContents()
```

### Return Value {#return-value-1}

Collection of MessageInfo.

### See Also {#see-also-1}

* class [MessageInfoCollection](../../messageinfocollection/)
* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)

---

## GetContents(MessageKind) {#getcontents_1}

Get collection of messages.

```csharp
public MessageInfoCollection GetContents(MessageKind kind)
```

| Parameter | Type | Description |
| --- | --- | --- |
| kind | MessageKind | The message kind. |

### Return Value {#return-value-2}

Collection of MessageInfo.

### See Also {#see-also-2}

* class [MessageInfoCollection](../../messageinfocollection/)
* enum [MessageKind](../../messagekind/)
* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)

---

## GetContents(MailQuery) {#getcontents_2}

Get collection of messages.

```csharp
public MessageInfoCollection GetContents(MailQuery query)
```

| Parameter | Type | Description |
| --- | --- | --- |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) that represents search query. |

### Return Value {#return-value-3}

Collection of MessageInfo.

### See Also {#see-also-3}

* class [MessageInfoCollection](../../messageinfocollection/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)

---

## GetContents(MailQuery, int, int) {#getcontents_3}

Gets the collection of messages.

```csharp
public MessageInfoCollection GetContents(MailQuery query, int startIndex, int count)
```

| Parameter | Type | Description |
| --- | --- | --- |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) that represents search query. |
| startIndex | Int32 | The start message index. |
| count | Int32 | The number of messages that will be retrieved. |

### Return Value {#return-value-4}

Collection of MessageInfo.

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| ArgumentOutOfRangeException | throws, if startIndex less than 0. |
| ArgumentOutOfRangeException | throws, if startIndex more or equal to total message count that folder contains. |

## Remarks {#remarks}

If “count” param is less than 0 or more than remained message count then remained message count will be returned.

### See Also {#see-also-4}

* class [MessageInfoCollection](../../messageinfocollection/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)

---

## GetContents(int, int) {#getcontents_5}

Gets the collection of messages.

```csharp
public MessageInfoCollection GetContents(int startIndex, int count)
```

| Parameter | Type | Description |
| --- | --- | --- |
| startIndex | Int32 | The start message index. |
| count | Int32 | The number of messages that will be retrieved. |

### Return Value {#return-value-5}

Collection of MessageInfo.

### Exceptions {#exceptions-1}

| exception | condition |
| --- | --- |
| ArgumentOutOfRangeException | throws, if startIndex less than 0. |
| ArgumentOutOfRangeException | throws, if startIndex more or equal to total message count that folder contains. |

## Remarks {#remarks-1}

If “count” param is less than 0 or more than remained message count then remained message count will be returned.

### See Also {#see-also-5}

* class [MessageInfoCollection](../../messageinfocollection/)
* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)
