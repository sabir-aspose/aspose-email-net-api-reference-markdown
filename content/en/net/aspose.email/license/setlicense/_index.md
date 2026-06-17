---
title: "License.SetLicense"
second_title: "Aspose.Email for .NET API Reference"
description: "License method. Licenses the component"
type: docs
url: "/net/aspose.email/license/setlicense/"
source_url: "https://reference.aspose.com/email/net/aspose.email/license/setlicense/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:53:59+00:00"
---
## SetLicense(string) {#setlicense_2}

Licenses the component.

```csharp
public void SetLicense(string licenseName)
```

## Remarks {#remarks}

Tries to find the license in the following locations:

1. Explicit path.
2. The folder of the component assembly.
3. The folder of the client’s calling assembly.
4. The folder of the entry assembly.
5. An embedded resource in the client’s calling assembly.

**Note:**On the .NET Compact Framework, tries to find the license only in these locations:

1. Explicit path.
2. An embedded resource in the client’s calling assembly.
3. The folder of the component jar file.

## Examples {#examples}

In this example, an attempt will be made to find a license file named MyLicense.lic in the folder that contains the component, in the folder that contains the calling assembly, in the folder of the entry assembly and then in the embedded resources of the calling assembly.

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");

[Visual Basic]

Dim license As License = New License
license.SetLicense("MyLicense.lic")
```

the component jar file:

```csharp
License license = new License();
license.setLicense("MyLicense.lic");
```

Can be a full or short file name or name of an embedded resource. Use an empty string to switch to evaluation mode.

### See Also {#see-also}

* class [License](../)
* namespace [Aspose.Email](../../license/)
* assembly [Aspose.Email](../../../)

---

## SetLicense(Stream) {#setlicense_1}

Licenses the component.

```csharp
public void SetLicense(Stream stream)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | Stream | A stream that contains the license. |

## Remarks {#remarks-1}

Use this method to load a license from a stream.

## Examples {#examples-1}

```csharp
[C#]

License license = new License();
license.SetLicense(myStream);

[Visual Basic]

Dim license as License = new License
license.SetLicense(myStream)

License license = new License();
license.setLicense(myStream);
```

### See Also {#see-also-1}

* class [License](../)
* namespace [Aspose.Email](../../license/)
* assembly [Aspose.Email](../../../)

---

## SetLicense(FileInfo) {#setlicense}

Licenses the component.

```csharp
public void SetLicense(FileInfo licenseFile)
```

| Parameter | Type | Description |
| --- | --- | --- |
| licenseFile | FileInfo | File of licenseFileInfo. |

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| ArgumentNullException | *licenseFile* is null. |
| FileNotFoundException | The file is not found. |
| UnauthorizedAccessException | The file is read-only or is a directory. |
| DirectoryNotFoundException | The specified path is invalid, such as being on an unmapped drive. |
| IOException | The file is already open. |

### See Also {#see-also-2}

* class [License](../)
* namespace [Aspose.Email](../../license/)
* assembly [Aspose.Email](../../../)
