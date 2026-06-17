---
title: "FollowUpManager.SetFlagForRecipients"
second_title: "Aspose.Email for .NET API Reference"
description: "FollowUpManager method. Sets the flag for a draft message to remind recipients to followup"
type: docs
url: "/net/aspose.email.mapi/followupmanager/setflagforrecipients/"
source_url: "https://reference.aspose.com/email/net/aspose.email.mapi/followupmanager/setflagforrecipients/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:23:18+00:00"
---
## SetFlagForRecipients(MapiMessageItemBase, string) {#setflagforrecipients}

Sets the flag for a draft message to remind recipients to follow-up.

```csharp
public static void SetFlagForRecipients(MapiMessageItemBase message, string flagRequest)
```

| Parameter | Type | Description |
| --- | --- | --- |
| message | MapiMessageItemBase | The [`MapiMessageItemBase`](../../mapimessageitembase/) in which a flag will be set. |
| flagRequest | String | A string indicating the requested action action for recipients of an e-mail message. |

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| ArgumentNullException | If *message* is null. |
| ArgumentException | If *flagRequest* is null or empty. |
| InvalidOperationException | If message is not set on a draft mode. |

### See Also {#see-also}

* class [MapiMessageItemBase](../../mapimessageitembase/)
* class [FollowUpManager](../)
* namespace [Aspose.Email.Mapi](../../followupmanager/)
* assembly [Aspose.Email](../../../)

---

## SetFlagForRecipients(MapiMessageItemBase, string, DateTime) {#setflagforrecipients_1}

Sets the flag for a draft message to remind recipients to follow-up.

```csharp
public static void SetFlagForRecipients(MapiMessageItemBase message, string flagRequest, 
    DateTime reminderTime)
```

| Parameter | Type | Description |
| --- | --- | --- |
| message | MapiMessageItemBase | The [`MapiMessageItemBase`](../../mapimessageitembase/) in which a flag will be set. |
| flagRequest | String | A string indicating the requested action action for recipients of an e-mail message. |
| reminderTime | DateTime | A date indicating the date and time at which the reminder should occur. |

### Exceptions {#exceptions-1}

| exception | condition |
| --- | --- |
| ArgumentNullException | If *message* is null. |
| ArgumentException | If *flagRequest* is null or empty. |
| InvalidOperationException | If message is not set on a draft mode. |

### See Also {#see-also-1}

* class [MapiMessageItemBase](../../mapimessageitembase/)
* class [FollowUpManager](../)
* namespace [Aspose.Email.Mapi](../../followupmanager/)
* assembly [Aspose.Email](../../../)
