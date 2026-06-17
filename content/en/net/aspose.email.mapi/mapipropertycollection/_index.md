---
title: "Class MapiPropertyCollection"
second_title: "Aspose.Email for .NET API Reference"
description: "Aspose.Email.Mapi.MapiPropertyCollection class. Represents the collection of MapiProperty items"
type: docs
url: "/net/aspose.email.mapi/mapipropertycollection/"
source_url: "https://reference.aspose.com/email/net/aspose.email.mapi/mapipropertycollection/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:32:00+00:00"
---
## MapiPropertyCollection class {#mapipropertycollection-class}

Represents the collection of MapiProperty items.

```csharp
public class MapiPropertyCollection : IDictionary<long, MapiProperty>, INamedPropertyTagProvider
```

## Constructors {#constructors}

| Name | Description |
| --- | --- |
| [MapiPropertyCollection](mapipropertycollection/)() | Creates a new instance of class MapiProperty. |

## Properties {#properties}

| Name | Description |
| --- | --- |
| [Count](../../aspose.email.mapi/mapipropertycollection/count/) { get; } | Gets the number of elements contained in the collection. |
| [IsReadOnly](../../aspose.email.mapi/mapipropertycollection/isreadonly/) { get; } | Gets a value indicating whether the collection is read only. |
| [Item](../../aspose.email.mapi/mapipropertycollection/item/) { get; set; } | Gets or sets the value associated with the specified key. (2 indexers) |
| [Keys](../../aspose.email.mapi/mapipropertycollection/keys/) { get; } | Gets a System.Collections.Generic.ICollection<long> containing the keys in the collection. |
| [Values](../../aspose.email.mapi/mapipropertycollection/values/) { get; } | Gets an System.Collections.Generic.ICollection<MapiProperty> containing the values in the collection. |

## Methods {#methods}

| Name | Description |
| --- | --- |
| [Add](../../aspose.email.mapi/mapipropertycollection/add/#add_2)(KeyValuePair<long, MapiProperty>) |  |
| virtual [Add](../../aspose.email.mapi/mapipropertycollection/add/#add)(MapiProperty) | Adds a MapiProperty item with specified tag. |
| virtual [Add](../../aspose.email.mapi/mapipropertycollection/add/#add_1)(long, MapiProperty) | Adds a MapiProperty item with specified tag. |
| [Clear](../../aspose.email.mapi/mapipropertycollection/clear/)() | Removes all of the elements from the collection. |
| [Contains](../../aspose.email.mapi/mapipropertycollection/contains/)(KeyValuePair<long, MapiProperty>) |  |
| [ContainsKey](../../aspose.email.mapi/mapipropertycollection/containskey/)(long) | Determines whether the collection contains a property with the specified tag. |
| [CopyTo](../../aspose.email.mapi/mapipropertycollection/copyto/)(KeyValuePair<long, MapiProperty>[], int) |  |
| [GetEnumerator](../../aspose.email.mapi/mapipropertycollection/getenumerator/)() |  |
| virtual [GetProperty](../../aspose.email.mapi/mapipropertycollection/getproperty/)(PropertyDescriptor) | Gets MAPI property by property descriptor. |
| [Remove](../../aspose.email.mapi/mapipropertycollection/remove/#remove_2)(KeyValuePair<long, MapiProperty>) |  |
| [Remove](../../aspose.email.mapi/mapipropertycollection/remove/#remove_1)(long) | Removes the property with the specified tag from the collection. |
| [Remove](../../aspose.email.mapi/mapipropertycollection/remove/#remove)(PropertyDescriptor) | Removes the property with the specified property descriptor from the collection. |
| [TryGetValue](../../aspose.email.mapi/mapipropertycollection/trygetvalue/)(long, out MapiProperty) | Gets the property associated with the specified tag. |

### See Also {#see-also}

* class [MapiProperty](../mapiproperty/)
* interface [INamedPropertyTagProvider](../inamedpropertytagprovider/)
* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)
