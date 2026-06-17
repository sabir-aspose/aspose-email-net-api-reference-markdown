---
title: "MailboxConverter.ConvertPersonalStorageToMbox"
second_title: "Aspose.Email for .NET API Reference"
description: "MailboxConverter method. Converts the PersonalStorage to mbox format using given path"
type: docs
url: "/net/aspose.email.storage/mailboxconverter/convertpersonalstoragetombox/"
source_url: "https://reference.aspose.com/email/net/aspose.email.storage/mailboxconverter/convertpersonalstoragetombox/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:47:24+00:00"
---
## ConvertPersonalStorageToMbox(PersonalStorage, string, MessageAcceptanceCallback) {#convertpersonalstoragetombox_1}

Converts the [`PersonalStorage`](../../../aspose.email.storage.pst/personalstorage/) to mbox format using given path.

```csharp
public static void ConvertPersonalStorageToMbox(PersonalStorage personalStorage, 
    string storagePath, MessageAcceptanceCallback acceptanceCallback)
```

| Parameter | Type | Description |
| --- | --- | --- |
| personalStorage | PersonalStorage | The personal storage. |
| storagePath | String | The path to save *personalStorage* structure to. |
| acceptanceCallback | MessageAcceptanceCallback | The acceptance callback, can be null. |

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| ArgumentNullException | If *personalStorage* is null. |
| ArgumentNullException | If *storagePath* is null. |

## Remarks {#remarks}

Resulting folder will contain an exact copy of the *personalStorage* e.g. directory tree will be recreated on disk.

### See Also {#see-also}

* class [PersonalStorage](../../../aspose.email.storage.pst/personalstorage/)
* delegate [MessageAcceptanceCallback](../../../aspose.email/messageacceptancecallback/)
* class [MailboxConverter](../)
* namespace [Aspose.Email.Storage](../../mailboxconverter/)
* assembly [Aspose.Email](../../../)

---

## ConvertPersonalStorageToMbox(PersonalStorage, MboxStorageWriter, MessageAcceptanceCallback) {#convertpersonalstoragetombox}

Converts the [`PersonalStorage`](../../../aspose.email.storage.pst/personalstorage/) to mbox format using given [`MboxStorageWriter`](../../../aspose.email.storage.mbox/mboxstoragewriter/).

```csharp
public static void ConvertPersonalStorageToMbox(PersonalStorage personalStorage, 
    MboxStorageWriter mboxStorageWriter, MessageAcceptanceCallback acceptanceCallback)
```

| Parameter | Type | Description |
| --- | --- | --- |
| personalStorage | PersonalStorage | The personal storage. |
| mboxStorageWriter | MboxStorageWriter | The mbox storage writer. |
| acceptanceCallback | MessageAcceptanceCallback | The acceptance callback, can be null. |

### Exceptions {#exceptions-1}

| exception | condition |
| --- | --- |
| ArgumentNullException | If *personalStorage* is null. |
| ArgumentNullException | If *mboxStorageWriter* is null. |

## Remarks {#remarks-1}

Resulting mbox storage will contain only one plain inbox folder with all messages, if you have to preserve the original structure of the storage, use XXX_method instead.

### See Also {#see-also-1}

* class [PersonalStorage](../../../aspose.email.storage.pst/personalstorage/)
* class [MboxStorageWriter](../../../aspose.email.storage.mbox/mboxstoragewriter/)
* delegate [MessageAcceptanceCallback](../../../aspose.email/messageacceptancecallback/)
* class [MailboxConverter](../)
* namespace [Aspose.Email.Storage](../../mailboxconverter/)
* assembly [Aspose.Email](../../../)
