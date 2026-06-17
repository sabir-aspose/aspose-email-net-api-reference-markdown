---
title: "Class License"
second_title: "Aspose.Email for .NET API Reference"
description: "Aspose.Email.License class. Provides methods to license the component"
type: docs
url: "/net/aspose.email/license/"
source_url: "https://reference.aspose.com/email/net/aspose.email/license/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:53:58+00:00"
---
## License class {#license-class}

Provides methods to license the component.

```csharp
public class License
```

## Constructors {#constructors}

| Name | Description |
| --- | --- |
| [License](license/)() | Initializes a new instance of this class. |

## Methods {#methods}

| Name | Description |
| --- | --- |
| [SetLicense](../../aspose.email/license/setlicense/#setlicense)(FileInfo) | Licenses the component. |
| [SetLicense](../../aspose.email/license/setlicense/#setlicense_1)(Stream) | Licenses the component. |
| [SetLicense](../../aspose.email/license/setlicense/#setlicense_2)(string) | Licenses the component. |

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

* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)
