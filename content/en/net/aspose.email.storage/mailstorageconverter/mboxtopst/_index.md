---
title: "MailStorageConverter.MboxToPst"
second_title: "Aspose.Email for .NET API Reference"
description: "MailStorageConverter method. Converts an Mbox storage to PST"
type: docs
url: "/net/aspose.email.storage/mailstorageconverter/mboxtopst/"
source_url: "https://reference.aspose.com/email/net/aspose.email.storage/mailstorageconverter/mboxtopst/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:47:26+00:00"
---
## MboxToPst(string, string) {#mboxtopst_7}

Converts an Mbox storage to PST.

```csharp
public static PersonalStorage MboxToPst(string mboxFileName, string pstFileName)
```

| Parameter | Type | Description |
| --- | --- | --- |
| mboxFileName | String | Mbox file name. |
| pstFileName | String | PST file name. |

### Return Value {#return-value}

A [`PersonalStorage`](../../../aspose.email.storage.pst/personalstorage/) object that represents the converted storage.

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| ArgumentException | If *mboxFileName* is null or empty. |
| ArgumentException | If *pstFileName* is null or empty. |

## Remarks {#remarks}

In addition the same set of exceptions can be thrown as for FileStream creation using the open/read, create/write mode.

### See Also {#see-also}

* class [PersonalStorage](../../../aspose.email.storage.pst/personalstorage/)
* class [MailStorageConverter](../)
* namespace [Aspose.Email.Storage](../../mailstorageconverter/)
* assembly [Aspose.Email](../../../)

---

## MboxToPst(string, string, MailHandler) {#mboxtopst_9}

Converts an Mbox storage to PST.

```csharp
public static PersonalStorage MboxToPst(string mboxFileName, string pstFileName, 
    MailHandler mailHandler)
```

| Parameter | Type | Description |
| --- | --- | --- |
| mboxFileName | String | Mbox file name. |
| pstFileName | String | PST file name. |
| mailHandler | MailHandler | The [`MailHandler`](../../mailstorageconverter.mailhandler/) delegate is called for each message that is read from Mbox. |

### Return Value {#return-value-1}

A [`PersonalStorage`](../../../aspose.email.storage.pst/personalstorage/) object that represents the converted storage.

### Exceptions {#exceptions-1}

| exception | condition |
| --- | --- |
| ArgumentException | If *mboxFileName* is null or empty. |
| ArgumentException | If *pstFileName* is null or empty. |

## Remarks {#remarks-1}

In addition the same set of exceptions can be thrown as for FileStream creation using the open/read, create/write mode.

### See Also {#see-also-1}

* class [PersonalStorage](../../../aspose.email.storage.pst/personalstorage/)
* delegate [MailHandler](../../mailstorageconverter.mailhandler/)
* class [MailStorageConverter](../)
* namespace [Aspose.Email.Storage](../../mailstorageconverter/)
* assembly [Aspose.Email](../../../)

---

## MboxToPst(Stream, string) {#mboxtopst_3}

Converts an Mbox storage to PST.

```csharp
public static PersonalStorage MboxToPst(Stream mboxrdDataStream, string pstFileName)
```

| Parameter | Type | Description |
| --- | --- | --- |
| mboxrdDataStream | Stream | A Stream that represents data in Mbox format. |
| pstFileName | String | PST file name. |

### Return Value {#return-value-2}

A [`PersonalStorage`](../../../aspose.email.storage.pst/personalstorage/) object that represents the converted storage.

### Exceptions {#exceptions-2}

| exception | condition |
| --- | --- |
| ArgumentNullException | If *mboxrdDataStream* is null. |
| ArgumentException | If *pstFileName* is null or empty. |

## Remarks {#remarks-2}

In addition the same set of exceptions can be thrown as for FileStream creation using the open/read, create/write mode.

### See Also {#see-also-2}

* class [PersonalStorage](../../../aspose.email.storage.pst/personalstorage/)
* class [MailStorageConverter](../)
* namespace [Aspose.Email.Storage](../../mailstorageconverter/)
* assembly [Aspose.Email](../../../)

---

## MboxToPst(Stream, string, MailHandler) {#mboxtopst_4}

Converts an Mbox storage to PST.

```csharp
public static PersonalStorage MboxToPst(Stream mboxrdDataStream, string pstFileName, 
    MailHandler mailHandler)
```

| Parameter | Type | Description |
| --- | --- | --- |
| mboxrdDataStream | Stream | A Stream that represents data in Mbox format. |
| pstFileName | String | PST file name. |
| mailHandler | MailHandler | The [`MailHandler`](../../mailstorageconverter.mailhandler/) delegate is called for each message that is read from Mbox. |

### Return Value {#return-value-3}

A [`PersonalStorage`](../../../aspose.email.storage.pst/personalstorage/) object that represents the converted storage.

### Exceptions {#exceptions-3}

| exception | condition |
| --- | --- |
| ArgumentNullException | If *mboxrdDataStream* is null. |
| ArgumentException | If *pstFileName* is null or empty. |

## Remarks {#remarks-3}

In addition the same set of exceptions can be thrown as for FileStream creation using the open/read, create/write mode.

### See Also {#see-also-3}

* class [PersonalStorage](../../../aspose.email.storage.pst/personalstorage/)
* delegate [MailHandler](../../mailstorageconverter.mailhandler/)
* class [MailStorageConverter](../)
* namespace [Aspose.Email.Storage](../../mailstorageconverter/)
* assembly [Aspose.Email](../../../)

---

## MboxToPst(string, Stream) {#mboxtopst_5}

Converts an Mbox storage to PST.

```csharp
public static PersonalStorage MboxToPst(string mboxFileName, Stream pstDataStream)
```

| Parameter | Type | Description |
| --- | --- | --- |
| mboxFileName | String | Mbox file name. |
| pstDataStream | Stream | A Stream that represents data in Pst format. |

### Return Value {#return-value-4}

A [`PersonalStorage`](../../../aspose.email.storage.pst/personalstorage/) object that represents the converted storage.

### Exceptions {#exceptions-4}

| exception | condition |
| --- | --- |
| ArgumentException | If *mboxFileName* is null or empty. |
| ArgumentNullException | If *pstDataStream* is null. |

## Remarks {#remarks-4}

In addition the same set of exceptions can be thrown as for FileStream creation using the open/read, create/write mode.

### See Also {#see-also-4}

* class [PersonalStorage](../../../aspose.email.storage.pst/personalstorage/)
* class [MailStorageConverter](../)
* namespace [Aspose.Email.Storage](../../mailstorageconverter/)
* assembly [Aspose.Email](../../../)

---

## MboxToPst(string, Stream, MailHandler) {#mboxtopst_6}

Converts an Mbox storage to PST.

```csharp
public static PersonalStorage MboxToPst(string mboxFileName, Stream pstDataStream, 
    MailHandler mailHandler)
```

| Parameter | Type | Description |
| --- | --- | --- |
| mboxFileName | String | Mbox file name. |
| pstDataStream | Stream | A Stream that represents data in Pst format. |
| mailHandler | MailHandler | The [`MailHandler`](../../mailstorageconverter.mailhandler/) delegate is called for each message that is read from Mbox. |

### Return Value {#return-value-5}

A [`PersonalStorage`](../../../aspose.email.storage.pst/personalstorage/) object that represents the converted storage.

### Exceptions {#exceptions-5}

| exception | condition |
| --- | --- |
| ArgumentException | If *mboxFileName* is null or empty. |
| ArgumentNullException | If *pstDataStream* is null. |

## Remarks {#remarks-5}

In addition the same set of exceptions can be thrown as for FileStream creation using the open/read, create/write mode.

### See Also {#see-also-5}

* class [PersonalStorage](../../../aspose.email.storage.pst/personalstorage/)
* delegate [MailHandler](../../mailstorageconverter.mailhandler/)
* class [MailStorageConverter](../)
* namespace [Aspose.Email.Storage](../../mailstorageconverter/)
* assembly [Aspose.Email](../../../)

---

## MboxToPst(Stream, Stream) {#mboxtopst}

Converts an Mbox storage to PST.

```csharp
public static PersonalStorage MboxToPst(Stream mboxrdDataStream, Stream pstDataStream)
```

| Parameter | Type | Description |
| --- | --- | --- |
| mboxrdDataStream | Stream | A Stream that represents data in Mbox format. |
| pstDataStream | Stream | A Stream that represents data in Pst format. |

### Return Value {#return-value-6}

A [`PersonalStorage`](../../../aspose.email.storage.pst/personalstorage/) object that represents the converted storage.

### Exceptions {#exceptions-6}

| exception | condition |
| --- | --- |
| ArgumentNullException | If *mboxrdDataStream* is null. |
| ArgumentNullException | If *pstDataStream* is null. |

### See Also {#see-also-6}

* class [PersonalStorage](../../../aspose.email.storage.pst/personalstorage/)
* class [MailStorageConverter](../)
* namespace [Aspose.Email.Storage](../../mailstorageconverter/)
* assembly [Aspose.Email](../../../)

---

## MboxToPst(Stream, Stream, MailHandler) {#mboxtopst_2}

Converts an Mbox storage to PST.

```csharp
public static PersonalStorage MboxToPst(Stream mboxrdDataStream, Stream pstDataStream, 
    MailHandler mailHandler)
```

| Parameter | Type | Description |
| --- | --- | --- |
| mboxrdDataStream | Stream | A Stream that represents data in Mbox format. |
| pstDataStream | Stream | A Stream that represents data in Pst format. |
| mailHandler | MailHandler | The [`MailHandler`](../../mailstorageconverter.mailhandler/) delegate is called for each message that is read from Mbox. |

### Return Value {#return-value-7}

A [`PersonalStorage`](../../../aspose.email.storage.pst/personalstorage/) object that represents the converted storage.

### Exceptions {#exceptions-7}

| exception | condition |
| --- | --- |
| ArgumentNullException | If *mboxrdDataStream* is null. |
| ArgumentNullException | If *pstDataStream* is null. |

### See Also {#see-also-7}

* class [PersonalStorage](../../../aspose.email.storage.pst/personalstorage/)
* delegate [MailHandler](../../mailstorageconverter.mailhandler/)
* class [MailStorageConverter](../)
* namespace [Aspose.Email.Storage](../../mailstorageconverter/)
* assembly [Aspose.Email](../../../)

---

## MboxToPst(MboxStorageReader, PersonalStorage, string, MailHandler) {#mboxtopst_11}

Converts an Mbox storage to PST.

```csharp
public static void MboxToPst(MboxStorageReader mboxStorageReader, PersonalStorage pst, 
    string pstFolderName, MailHandler mailHandler)
```

| Parameter | Type | Description |
| --- | --- | --- |
| mboxStorageReader | MboxStorageReader | An [`MboxStorageReader`](../../../aspose.email.storage.mbox/mboxstoragereader/) that represents an mbox-based mail storage reader. |
| pst | PersonalStorage | A [`PersonalStorage`](../../../aspose.email.storage.pst/personalstorage/) that represents a pst storage. |
| pstFolderName | String | The folder name, at the root of the pst, where Mbox messages will be added. If this folder doesn’t exist, it will be created. If the folder exists and isn’t empty, new messages will be added to the existing ones. |
| mailHandler | MailHandler | The [`MailHandler`](../../mailstorageconverter.mailhandler/) delegate is called for each message that is read from Mbox. |

### Return Value {#return-value-8}

A [`PersonalStorage`](../../../aspose.email.storage.pst/personalstorage/) object that represents the converted storage.

### Exceptions {#exceptions-8}

| exception | condition |
| --- | --- |
| ArgumentNullException | If *mboxStorageReader* is null. |
| ArgumentNullException | If *pst* is null. |

### See Also {#see-also-8}

* class [MboxStorageReader](../../../aspose.email.storage.mbox/mboxstoragereader/)
* class [PersonalStorage](../../../aspose.email.storage.pst/personalstorage/)
* delegate [MailHandler](../../mailstorageconverter.mailhandler/)
* class [MailStorageConverter](../)
* namespace [Aspose.Email.Storage](../../mailstorageconverter/)
* assembly [Aspose.Email](../../../)

---

## MboxToPst(string, string, MboxToPstConversionOptions) {#mboxtopst_8}

Converts an Mbox storage to PST.

```csharp
public static PersonalStorage MboxToPst(string mboxFileName, string pstFileName, 
    MboxToPstConversionOptions options)
```

| Parameter | Type | Description |
| --- | --- | --- |
| mboxFileName | String | Mbox file name. |
| pstFileName | String | PST file name. |
| options | MboxToPstConversionOptions | An [`MboxToPstConversionOptions`](../../mboxtopstconversionoptions/) additional options when converting from Mbox to PST |

### See Also {#see-also-9}

* class [PersonalStorage](../../../aspose.email.storage.pst/personalstorage/)
* class [MboxToPstConversionOptions](../../mboxtopstconversionoptions/)
* class [MailStorageConverter](../)
* namespace [Aspose.Email.Storage](../../mailstorageconverter/)
* assembly [Aspose.Email](../../../)

---

## MboxToPst(Stream, Stream, MboxToPstConversionOptions) {#mboxtopst_1}

Converts an Mbox storage to PST.

```csharp
public static PersonalStorage MboxToPst(Stream mboxrdDataStream, Stream pstDataStream, 
    MboxToPstConversionOptions options)
```

| Parameter | Type | Description |
| --- | --- | --- |
| mboxrdDataStream | Stream | A Stream that represents data in Mbox format. |
| pstDataStream | Stream | A Stream that represents data in Pst format. |
| options | MboxToPstConversionOptions | An [`MboxToPstConversionOptions`](../../mboxtopstconversionoptions/) additional options when converting from Mbox to PST |

### See Also {#see-also-10}

* class [PersonalStorage](../../../aspose.email.storage.pst/personalstorage/)
* class [MboxToPstConversionOptions](../../mboxtopstconversionoptions/)
* class [MailStorageConverter](../)
* namespace [Aspose.Email.Storage](../../mailstorageconverter/)
* assembly [Aspose.Email](../../../)

---

## MboxToPst(MboxStorageReader, PersonalStorage, string, MboxToPstConversionOptions) {#mboxtopst_10}

Converts an Mbox storage to PST.

```csharp
public static void MboxToPst(MboxStorageReader mboxStorageReader, PersonalStorage pst, 
    string pstFolderName, MboxToPstConversionOptions options)
```

| Parameter | Type | Description |
| --- | --- | --- |
| mboxStorageReader | MboxStorageReader | An [`MboxStorageReader`](../../../aspose.email.storage.mbox/mboxstoragereader/) that represents an mbox-based mail storage reader. |
| pst | PersonalStorage | A [`PersonalStorage`](../../../aspose.email.storage.pst/personalstorage/) that represents a pst storage. |
| pstFolderName | String | The folder name, at the root of the pst, where Mbox messages will be added. If this folder doesn’t exist, it will be created. If the folder exists and isn’t empty, new messages will be added to the existing ones. |
| options | MboxToPstConversionOptions | An [`MboxToPstConversionOptions`](../../mboxtopstconversionoptions/) additional options when converting from Mbox to PST |

### See Also {#see-also-11}

* class [MboxStorageReader](../../../aspose.email.storage.mbox/mboxstoragereader/)
* class [PersonalStorage](../../../aspose.email.storage.pst/personalstorage/)
* class [MboxToPstConversionOptions](../../mboxtopstconversionoptions/)
* class [MailStorageConverter](../)
* namespace [Aspose.Email.Storage](../../mailstorageconverter/)
* assembly [Aspose.Email](../../../)
