---
title: "MapiRecipientCollection.Add"
second_title: "Aspose.Email for .NET API Reference"
description: "MapiRecipientCollection method. Adds the new recipient"
type: docs
url: "/net/aspose.email.mapi/mapirecipientcollection/add/"
source_url: "https://reference.aspose.com/email/net/aspose.email.mapi/mapirecipientcollection/add/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:32:46+00:00"
---
## Add(string, string, MapiRecipientType) {#add_2}

Adds the new recipient.

```csharp
public void Add(string address, string displayName, MapiRecipientType recipientType)
```

| Parameter | Type | Description |
| --- | --- | --- |
| address | String | The mail address of recipient. |
| displayName | String | The display name of recipient. |
| recipientType | MapiRecipientType | Type of the recipient. |

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| ArgumentNullException | throws if recipient address is null or empty. |
| ArgumentException | throws if recipient address is not in a recognized format. |

## Remarks {#remarks}

When adding a new recepient, the value of either MapiMessage.DisplayTo or MapiMessage.DisplayBcc or MapiMessage.DisplayCC is also updated depending on the type of recepient.

### See Also {#see-also}

* enum [MapiRecipientType](../../mapirecipienttype/)
* class [MapiRecipientCollection](../)
* namespace [Aspose.Email.Mapi](../../mapirecipientcollection/)
* assembly [Aspose.Email](../../../)

---

## Add(string, string, string, MapiRecipientType) {#add_3}

Adds the new recipient.

```csharp
public void Add(string address, string addressType, string displayName, 
    MapiRecipientType recipientType)
```

| Parameter | Type | Description |
| --- | --- | --- |
| address | String | The mail address of recipient. |
| addressType | String | The type of address. |
| displayName | String | The display name of recipient. |
| recipientType | MapiRecipientType | Type of the recipient. |

### Exceptions {#exceptions-1}

| exception | condition |
| --- | --- |
| ArgumentNullException | throws if recipient address is null or empty. |
| ArgumentException | throws if recipient address is not in a recognized format. |

## Remarks {#remarks-1}

When adding a new recepient, the value of either MapiMessage.DisplayTo or MapiMessage.DisplayBcc or MapiMessage.DisplayCC is also updated depending on the type of recepient.

### See Also {#see-also-1}

* enum [MapiRecipientType](../../mapirecipienttype/)
* class [MapiRecipientCollection](../)
* namespace [Aspose.Email.Mapi](../../mapirecipientcollection/)
* assembly [Aspose.Email](../../../)

---

## Add(MapiRecipient) {#add}

Adds an object to the end of the Collection.

```csharp
public void Add(MapiRecipient item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | MapiRecipient | The object to be added to the end of the Collection. The value can be null for reference types. |

### See Also {#see-also-2}

* class [MapiRecipient](../../mapirecipient/)
* class [MapiRecipientCollection](../)
* namespace [Aspose.Email.Mapi](../../mapirecipientcollection/)
* assembly [Aspose.Email](../../../)
