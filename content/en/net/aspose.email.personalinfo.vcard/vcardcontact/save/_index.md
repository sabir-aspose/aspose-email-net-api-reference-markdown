---
title: "VCardContact.Save"
second_title: "Aspose.Email for .NET API Reference"
description: "VCardContact method. Saves this MapiContact to the vCard file with a default options. The supported vCard version is 2.1"
type: docs
url: "/net/aspose.email.personalinfo.vcard/vcardcontact/save/"
source_url: "https://reference.aspose.com/email/net/aspose.email.personalinfo.vcard/vcardcontact/save/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:35:35+00:00"
---
## Save(string) {#save_3}

Saves this [`MapiContact`](../../../aspose.email.mapi/mapicontact/) to the vCard file with a default options. The supported vCard version is 2.1

```csharp
public void Save(string filePath)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String | A vCard file name |

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| ArgumentException | *filePath* is `null` or `empty` |

### See Also {#see-also}

* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)

---

## Save(string, ContactSaveFormat) {#save_4}

Saves this [`MapiContact`](../../../aspose.email.mapi/mapicontact/) to the specified file with a format using the default options. The supported save format is vCard.

```csharp
public void Save(string filePath, ContactSaveFormat saveFormat)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String | A vCard file name |
| saveFormat | ContactSaveFormat | A save format |

### Exceptions {#exceptions-1}

| exception | condition |
| --- | --- |
| ArgumentException | *filePath* is `null` or `empty` |
| NotSupportedException | the specified format is not supported |

### See Also {#see-also-1}

* enum [ContactSaveFormat](../../../aspose.email.mapi/contactsaveformat/)
* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)

---

## Save(string, ContactSaveOptions) {#save_5}

Saves this [`MapiContact`](../../../aspose.email.mapi/mapicontact/) into file using specified save options. The supported save options is [`VCardSaveOptions`](../../vcardsaveoptions/)

```csharp
public void Save(string filePath, ContactSaveOptions saveOptions)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String | A vCard file name |
| saveOptions | ContactSaveOptions | A save options |

### Exceptions {#exceptions-2}

| exception | condition |
| --- | --- |
| ArgumentException | *filePath* is `null` or `empty` |
| ArgumentNullException | *saveOptions* is `null` |
| NotSupportedException | some save option is not supported |

### See Also {#see-also-2}

* class [ContactSaveOptions](../../../aspose.email.mapi/contactsaveoptions/)
* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream) {#save}

Saves this [`MapiContact`](../../../aspose.email.mapi/mapicontact/) into the given stream with vCard format. The supported vCard version is 2.1

```csharp
public void Save(Stream stream)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | Stream | A stream to save to |

### Exceptions {#exceptions-3}

| exception | condition |
| --- | --- |
| ArgumentNullException | *stream* is `null` |
| NotSupportedException | *stream* does not support writing |

### See Also {#see-also-3}

* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream, ContactSaveFormat) {#save_1}

Saves this [`MapiContact`](../../../aspose.email.mapi/mapicontact/) to the given stream with a format using the default options. The supported save format is vCard

```csharp
public void Save(Stream stream, ContactSaveFormat saveFormat)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | Stream | A stream to save to |
| saveFormat | ContactSaveFormat | A save format |

### Exceptions {#exceptions-4}

| exception | condition |
| --- | --- |
| ArgumentNullException | *stream* is `null` |
| NotSupportedException | *stream* does not support writing |
| NotSupportedException | The specified format is not supported |

### See Also {#see-also-4}

* enum [ContactSaveFormat](../../../aspose.email.mapi/contactsaveformat/)
* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream, ContactSaveOptions) {#save_2}

Saves this [`MapiContact`](../../../aspose.email.mapi/mapicontact/) to the given stream using specified save options. The supported save options is [`VCardSaveOptions`](../../vcardsaveoptions/)

```csharp
public void Save(Stream stream, ContactSaveOptions saveOptions)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | Stream | A stream to save to |
| saveOptions | ContactSaveOptions | A save options |

### Exceptions {#exceptions-5}

| exception | condition |
| --- | --- |
| ArgumentNullException | *stream* or *saveOptions* is `null` |
| NotSupportedException | *stream* does not support writing |
| ArgumentException | incorrect *saveOptions* |
| NotSupportedException | some save option is not supported |

### See Also {#see-also-5}

* class [ContactSaveOptions](../../../aspose.email.mapi/contactsaveoptions/)
* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)
