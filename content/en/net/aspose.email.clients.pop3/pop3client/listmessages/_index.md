---
title: "Pop3Client.ListMessages"
second_title: "Aspose.Email for .NET API Reference"
description: "Pop3Client method. Lists the messages. Gets an information for earch message"
type: docs
url: "/net/aspose.email.clients.pop3/pop3client/listmessages/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.pop3/pop3client/listmessages/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:18:23+00:00"
---
## ListMessages(IEnumerable<string>) {#listmessages_13}

Lists the messages. Gets an information for earch message

```csharp
public Pop3MessageInfoCollection ListMessages(IEnumerable<string> uniqueIdLst)
```

| Parameter | Type | Description |
| --- | --- | --- |
| uniqueIdLst | IEnumerable`1 | UniqueId list for [`Pop3MessageInfo`](../../pop3messageinfo/) to retrieve from a server. |

### Return Value {#return-value}

Pop3MessageInfoCollection

## Remarks {#remarks}

Note that messages marked as deleted are not listed

### See Also {#see-also}

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(IEnumerable<int>) {#listmessages_12}

Lists the messages. Gets an information for earch message

```csharp
public Pop3MessageInfoCollection ListMessages(IEnumerable<int> sequenceNumberLst)
```

| Parameter | Type | Description |
| --- | --- | --- |
| sequenceNumberLst | IEnumerable`1 | sequenceNumber list for [`Pop3MessageInfo`](../../pop3messageinfo/) to retrieve from a server. |

### Return Value {#return-value-1}

Pop3MessageInfoCollection

## Remarks {#remarks-1}

Note that messages marked as deleted are not listed

### See Also {#see-also-1}

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(IConnection, IEnumerable<string>) {#listmessages_7}

Lists the messages. Gets an information for earch message

```csharp
public Pop3MessageInfoCollection ListMessages(IConnection connection, 
    IEnumerable<string> uniqueIdLst)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| uniqueIdLst | IEnumerable`1 | UniqueId list for [`Pop3MessageInfo`](../../pop3messageinfo/) to retrieve from a server. |

### Return Value {#return-value-2}

Pop3MessageInfoCollection

## Remarks {#remarks-2}

Note that messages marked as deleted are not listed

### See Also {#see-also-2}

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(IConnection, IEnumerable<int>) {#listmessages_6}

Lists the messages. Gets an information for earch message

```csharp
public Pop3MessageInfoCollection ListMessages(IConnection connection, 
    IEnumerable<int> sequenceNumberLst)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| sequenceNumberLst | IEnumerable`1 | sequenceNumber list for [`Pop3MessageInfo`](../../pop3messageinfo/) to retrieve from a server. |

### Return Value {#return-value-3}

Pop3MessageInfoCollection

## Remarks {#remarks-3}

Note that messages marked as deleted are not listed

### See Also {#see-also-3}

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(IConnection) {#listmessages_1}

Lists the messages. Gets an information for earch message

```csharp
public Pop3MessageInfoCollection ListMessages(IConnection connection)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |

### Return Value {#return-value-4}

Pop3MessageInfoCollection

## Remarks {#remarks-4}

Note that messages marked as deleted are not listed

### See Also {#see-also-4}

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(IConnection, bool) {#listmessages_5}

Lists the messages. Gets an information for earch message

```csharp
public Pop3MessageInfoCollection ListMessages(IConnection connection, bool closeTransaction)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| closeTransaction | Boolean | Indicates if current transaction has to be closed, before the list is retrieved. |

### Return Value {#return-value-5}

Pop3MessageInfoCollection

## Remarks {#remarks-5}

Note that messages marked as deleted are not listed

### See Also {#see-also-5}

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(IConnection, MailQuery) {#listmessages_4}

Lists the messages.

```csharp
public Pop3MessageInfoCollection ListMessages(IConnection connection, MailQuery query)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| query | MailQuery | The [`MailQuery`](../../../aspose.email.tools.search/mailquery/) object. |

### Return Value {#return-value-6}

Collection of Pop3MessageInfo objects.

### See Also {#see-also-6}

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(IConnection, Pop3ListFields) {#listmessages_2}

Lists the messages.

```csharp
public Pop3MessageInfoCollection ListMessages(IConnection connection, Pop3ListFields fields)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| fields | Pop3ListFields | The fields that we want get |

### Return Value {#return-value-7}

Pop3MessageInfoCollection

## Remarks {#remarks-6}

Note that messages marked as deleted are not listed

### See Also {#see-also-7}

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* enum [Pop3ListFields](../../pop3listfields/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(IConnection, Pop3ListFields, bool, MailQuery) {#listmessages_3}

Lists the messages.

```csharp
public Pop3MessageInfoCollection ListMessages(IConnection connection, Pop3ListFields fields, 
    bool closeTransaction, MailQuery query)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| fields | Pop3ListFields | The fields that we want get |
| closeTransaction | Boolean | Indicates if current transaction has to be closed, before the list is retrieved. |
| query | MailQuery | The [`MailQuery`](../../../aspose.email.tools.search/mailquery/) object. |

### Return Value {#return-value-8}

Pop3MessageInfoCollection

### See Also {#see-also-8}

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* enum [Pop3ListFields](../../pop3listfields/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessages() {#listmessages}

Lists the messages. Gets an information for earch message

```csharp
public Pop3MessageInfoCollection ListMessages()
```

### Return Value {#return-value-9}

Pop3MessageInfoCollection

## Remarks {#remarks-7}

Note that messages marked as deleted are not listed

### See Also {#see-also-9}

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(bool) {#listmessages_11}

Lists the messages. Gets an information for earch message

```csharp
public Pop3MessageInfoCollection ListMessages(bool closeTransaction)
```

| Parameter | Type | Description |
| --- | --- | --- |
| closeTransaction | Boolean | Indicates if current transaction has to be closed, before the list is retrieved. |

### Return Value {#return-value-10}

Pop3MessageInfoCollection

## Remarks {#remarks-8}

Note that messages marked as deleted are not listed

### See Also {#see-also-10}

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(MailQuery) {#listmessages_10}

Lists the messages.

```csharp
public Pop3MessageInfoCollection ListMessages(MailQuery query)
```

| Parameter | Type | Description |
| --- | --- | --- |
| query | MailQuery | The [`MailQuery`](../../../aspose.email.tools.search/mailquery/) object. |

### Return Value {#return-value-11}

Collection of Pop3MessageInfo objects.

### See Also {#see-also-11}

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(Pop3ListFields) {#listmessages_8}

Lists the messages.

```csharp
public Pop3MessageInfoCollection ListMessages(Pop3ListFields fields)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fields | Pop3ListFields | The fields that we want get |

### Return Value {#return-value-12}

Pop3MessageInfoCollection

## Remarks {#remarks-9}

Note that messages marked as deleted are not listed

### See Also {#see-also-12}

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* enum [Pop3ListFields](../../pop3listfields/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(Pop3ListFields, bool, MailQuery) {#listmessages_9}

Lists the messages.

```csharp
public Pop3MessageInfoCollection ListMessages(Pop3ListFields fields, bool closeTransaction, 
    MailQuery query)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fields | Pop3ListFields | The fields that we want get |
| closeTransaction | Boolean | Indicates if current transaction has to be closed, before the list is retrieved. |
| query | MailQuery | The [`MailQuery`](../../../aspose.email.tools.search/mailquery/) object. |

### Return Value {#return-value-13}

Pop3MessageInfoCollection

### See Also {#see-also-13}

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* enum [Pop3ListFields](../../pop3listfields/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)
