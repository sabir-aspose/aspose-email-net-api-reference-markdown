---
title: "PersonalStorage.Create"
second_title: "Aspose.Email for .NET API Reference"
description: "PersonalStorage method. Creates the new PST file with the specified file name"
type: docs
url: "/net/aspose.email.storage.pst/personalstorage/create/"
source_url: "https://reference.aspose.com/email/net/aspose.email.storage.pst/personalstorage/create/"
generated_from: "online-reference"
fetched_at: "2026-06-17T08:24:25+00:00"
---
## Create(string, FileFormatVersion) {#create_2}

Creates the new PST file with the specified file name.

```csharp
public static PersonalStorage Create(string fileName, FileFormatVersion version)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fileName | String | The full name of the file. |
| version | FileFormatVersion | The PST file version. |

### Return Value {#return-value}

A PersonalStorage object that represents the new PST.

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| NotImplementedException | throws if ANSI file version is created |
| ArgumentNullException | throws if file name is null or empty |

## Remarks {#remarks}

Note, only Unicode file version creation is supported now.

### See Also {#see-also}

* enum [FileFormatVersion](../../fileformatversion/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## Create(Stream, FileFormatVersion) {#create}

Creates the PST in a stream.

```csharp
public static PersonalStorage Create(Stream stream, FileFormatVersion version)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | Stream | The stream in which PST is created. |
| version | FileFormatVersion | The PST file version. |

### Return Value {#return-value-1}

A PersonalStorage object that represents the new PST.

### Exceptions {#exceptions-1}

| exception | condition |
| --- | --- |
| NotImplementedException | throws if ANSI file version is created |
| ArgumentNullException | throws if stream is null |

## Remarks {#remarks-1}

Note, only Unicode file version creation is supported now.

### See Also {#see-also-1}

* enum [FileFormatVersion](../../fileformatversion/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## Create(Stream, FileFormatVersion, bool) {#create_1}

Creates the PST in a stream.

```csharp
public static PersonalStorage Create(Stream stream, FileFormatVersion version, bool leaveStreamOpen)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | Stream | The stream in which PST is created. |
| version | FileFormatVersion | The PST file version. |
| leaveStreamOpen | Boolean | Leave stream open when PersonalStorage is disposed. |

### Return Value {#return-value-2}

A PersonalStorage object that represents the new PST.

### Exceptions {#exceptions-2}

| exception | condition |
| --- | --- |
| NotImplementedException | throws if ANSI file version is created |
| ArgumentNullException | throws if stream is null |

## Remarks {#remarks-2}

Note, only Unicode file version creation is supported now.

### See Also {#see-also-2}

* enum [FileFormatVersion](../../fileformatversion/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)
