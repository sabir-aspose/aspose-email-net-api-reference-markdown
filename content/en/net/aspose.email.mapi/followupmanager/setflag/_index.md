---
title: "FollowUpManager.SetFlag"
second_title: "Aspose.Email for .NET API Reference"
description: "FollowUpManager method. Sets the followup flag for a message"
type: docs
url: "/net/aspose.email.mapi/followupmanager/setflag/"
source_url: "https://reference.aspose.com/email/net/aspose.email.mapi/followupmanager/setflag/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:23:17+00:00"
---
## SetFlag(MapiMessageItemBase, string) {#setflag}

Sets the follow-up flag for a message.

```csharp
public static void SetFlag(MapiMessageItemBase message, string flagRequest)
```

| Parameter | Type | Description |
| --- | --- | --- |
| message | MapiMessageItemBase | The [`MapiMessageItemBase`](../../mapimessageitembase/) in which a flag will be set. |
| flagRequest | String | A string indicating the requested action for an e-mail message. |

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| ArgumentException | If *flagRequest* is null or empty. |
| ArgumentNullException | If *message* is null. |

### See Also {#see-also}

* class [MapiMessageItemBase](../../mapimessageitembase/)
* class [FollowUpManager](../)
* namespace [Aspose.Email.Mapi](../../followupmanager/)
* assembly [Aspose.Email](../../../)

---

## SetFlag(MapiMessageItemBase, string, DateTime, DateTime) {#setflag_1}

Sets the follow-up flag for a message.

```csharp
public static void SetFlag(MapiMessageItemBase message, string flagRequest, DateTime startDate, 
    DateTime dueDate)
```

| Parameter | Type | Description |
| --- | --- | --- |
| message | MapiMessageItemBase | The [`MapiMessageItemBase`](../../mapimessageitembase/) in which a flag will be set. |
| flagRequest | String | A string indicating the requested action for an e-mail message. |
| startDate | DateTime | The start date. |
| dueDate | DateTime | The due date. |

### Exceptions {#exceptions-1}

| exception | condition |
| --- | --- |
| ArgumentException | If *flagRequest* is null or empty. |
| ArgumentNullException | If *message* is null. |

### See Also {#see-also-1}

* class [MapiMessageItemBase](../../mapimessageitembase/)
* class [FollowUpManager](../)
* namespace [Aspose.Email.Mapi](../../followupmanager/)
* assembly [Aspose.Email](../../../)
