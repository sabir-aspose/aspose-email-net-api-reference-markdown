---
title: "MapiMessage.AddCustomProperty"
second_title: "Aspose.Email for .NET API Reference"
description: "MapiMessage method. Adds the custom property"
type: docs
url: "/net/aspose.email.mapi/mapimessage/addcustomproperty/"
source_url: "https://reference.aspose.com/email/net/aspose.email.mapi/mapimessage/addcustomproperty/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:29:31+00:00"
---
## AddCustomProperty(MapiProperty, string) {#addcustomproperty}

Adds the custom property.

```csharp
public void AddCustomProperty(MapiProperty property, string stringNameId)
```

| Parameter | Type | Description |
| --- | --- | --- |
| property | MapiProperty | The property[`MapiProperty`](../../mapiproperty/). |
| stringNameId | String | The name of propertyString. |

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| ArgumentNullException | If *property* is null. |
| ArgumentException | If property data is null. |
| NotSupportedException | If data type is not supported yet. |

### See Also {#see-also}

* class [MapiProperty](../../mapiproperty/)
* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)

---

## AddCustomProperty(MapiPropertyType, byte[], string) {#addcustomproperty_1}

Adds the custom property.

```csharp
public void AddCustomProperty(MapiPropertyType type, byte[] data, string stringNameId)
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | MapiPropertyType | Type of MapiProperty[`MapiPropertyType`](../../mapipropertytype/) |
| data | Byte[] | MapiProperty data.Byte |
| stringNameId | String | The name of propertyString. |

### Exceptions {#exceptions-1}

| exception | condition |
| --- | --- |
| ArgumentException | If property data is null. |
| NotSupportedException | If data type is not supported yet. |

### See Also {#see-also-1}

* enum [MapiPropertyType](../../mapipropertytype/)
* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)
