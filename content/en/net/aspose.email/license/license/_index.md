---
title: "License.License"
second_title: "Aspose.Email for .NET API Reference"
description: "License constructor. Initializes a new instance of this class"
type: docs
url: "/net/aspose.email/license/license/"
source_url: "https://reference.aspose.com/email/net/aspose.email/license/license/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:53:59+00:00"
---
## License constructor {#license-constructor}

Initializes a new instance of this class.

```csharp
public License()
```

## Examples {#examples}

In this example, an attempt will be made to find a license file named MyLicense.lic in the folder that contains the component, in the folder that contains the calling assembly, in the folder of the entry assembly and then in the embedded resources of the calling assembly.

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");

[Visual Basic]

Dim license As license = New license
License.SetLicense("MyLicense.lic")
```

the component jar file:

```csharp
License license = new License();
license.setLicense("MyLicense.lic");
```

### See Also {#see-also}

* class [License](../)
* namespace [Aspose.Email](../../license/)
* assembly [Aspose.Email](../../../)
