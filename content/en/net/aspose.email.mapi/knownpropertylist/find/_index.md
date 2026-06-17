---
title: "KnownPropertyList.Find"
second_title: "Aspose.Email for .NET API Reference"
description: "KnownPropertyList method. Finds properties in list according to its PropertySet"
type: docs
url: "/net/aspose.email.mapi/knownpropertylist/find/"
source_url: "https://reference.aspose.com/email/net/aspose.email.mapi/knownpropertylist/find/"
generated_from: "online-reference"
fetched_at: "2026-06-17T07:33:53+00:00"
---
## Find(params Guid[]) {#find_8}

Finds properties in list according to its PropertySet

```csharp
public PropertyDescriptor[] Find(params Guid[] propertySets)
```

| Parameter | Type | Description |
| --- | --- | --- |
| propertySets | Guid[] | PropertySet to find |

### Return Value {#return-value}

Array of [`PropertyDescriptor`](../../propertydescriptor/) objects with required PropertySet if found in the list; otherwise empty array.

### See Also {#see-also}

* class [PropertyDescriptor](../../propertydescriptor/)
* class [KnownPropertyList](../)
* namespace [Aspose.Email.Mapi](../../knownpropertylist/)
* assembly [Aspose.Email](../../../)

---

## Find(string) {#find_7}

Finds property in list with specified name

```csharp
public PropertyDescriptor Find(string name)
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | String | The name used to refer to the property. |

### Return Value {#return-value-1}

[`PropertyDescriptor`](../../propertydescriptor/) object if found in the list; otherwise null.

### See Also {#see-also-1}

* class [PropertyDescriptor](../../propertydescriptor/)
* class [KnownPropertyList](../)
* namespace [Aspose.Email.Mapi](../../knownpropertylist/)
* assembly [Aspose.Email](../../../)

---

## Find(int, PropertyDataType) {#find_4}

Finds [`PidTagPropertyDescriptor`](../../pidtagpropertydescriptor/) property in list

```csharp
public PidTagPropertyDescriptor Find(int id, PropertyDataType type)
```

| Parameter | Type | Description |
| --- | --- | --- |
| id | Int32 | id to find |
| type | PropertyDataType | Data type of a property |

### Return Value {#return-value-2}

[`PidTagPropertyDescriptor`](../../pidtagpropertydescriptor/) object with defined tag if found in the list; otherwise null.

### See Also {#see-also-2}

* class [PidTagPropertyDescriptor](../../pidtagpropertydescriptor/)
* enum [PropertyDataType](../../propertydatatype/)
* class [KnownPropertyList](../)
* namespace [Aspose.Email.Mapi](../../knownpropertylist/)
* assembly [Aspose.Email](../../../)

---

## Find(int) {#find_6}

Finds [`PidTagPropertyDescriptor`](../../pidtagpropertydescriptor/) properties in list

```csharp
public PidTagPropertyDescriptor[] Find(int id)
```

| Parameter | Type | Description |
| --- | --- | --- |
| id | Int32 | id to find |

### Return Value {#return-value-3}

[`PidTagPropertyDescriptor`](../../pidtagpropertydescriptor/) Array of objects with defined tag if found in the list; otherwise empty array.

### See Also {#see-also-3}

* class [PidTagPropertyDescriptor](../../pidtagpropertydescriptor/)
* class [KnownPropertyList](../)
* namespace [Aspose.Email.Mapi](../../knownpropertylist/)
* assembly [Aspose.Email](../../../)

---

## Find(long) {#find_5}

Finds [`PidTagPropertyDescriptor`](../../pidtagpropertydescriptor/) property in list

```csharp
public PidTagPropertyDescriptor Find(long tag)
```

| Parameter | Type | Description |
| --- | --- | --- |
| tag | Int64 | Tag to find |

### Return Value {#return-value-4}

[`PidTagPropertyDescriptor`](../../pidtagpropertydescriptor/) object with defined tag if found in the list; otherwise null.

### See Also {#see-also-4}

* class [PidTagPropertyDescriptor](../../pidtagpropertydescriptor/)
* class [KnownPropertyList](../)
* namespace [Aspose.Email.Mapi](../../knownpropertylist/)
* assembly [Aspose.Email](../../../)

---

## Find(string, PropertyDataType, Guid) {#find_2}

Finds [`PidNamePropertyDescriptor`](../../pidnamepropertydescriptor/) property in list according to required parameters

```csharp
public PidNamePropertyDescriptor Find(string name, PropertyDataType type, Guid propertySet)
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | String | Name of a property |
| type | PropertyDataType | Data type of a property |
| propertySet | Guid | PropertySet of a property |

### Return Value {#return-value-5}

[`PidNamePropertyDescriptor`](../../pidnamepropertydescriptor/) object if found in the list; otherwise null.

### See Also {#see-also-5}

* class [PidNamePropertyDescriptor](../../pidnamepropertydescriptor/)
* enum [PropertyDataType](../../propertydatatype/)
* class [KnownPropertyList](../)
* namespace [Aspose.Email.Mapi](../../knownpropertylist/)
* assembly [Aspose.Email](../../../)

---

## Find(string, Guid) {#find_3}

Finds [`PidNamePropertyDescriptor`](../../pidnamepropertydescriptor/) property in list according to required parameters This is simplified search operation without data type comparison.

```csharp
public PidNamePropertyDescriptor Find(string name, Guid propertySet)
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | String | Name of a property |
| propertySet | Guid | PropertySet of a property |

### Return Value {#return-value-6}

[`PidNamePropertyDescriptor`](../../pidnamepropertydescriptor/) object if found in the list; otherwise null.

### See Also {#see-also-6}

* class [PidNamePropertyDescriptor](../../pidnamepropertydescriptor/)
* class [KnownPropertyList](../)
* namespace [Aspose.Email.Mapi](../../knownpropertylist/)
* assembly [Aspose.Email](../../../)

---

## Find(long, PropertyDataType, Guid) {#find}

Finds [`PidLidPropertyDescriptor`](../../pidlidpropertydescriptor/) property in list according to required parameters

```csharp
public PidLidPropertyDescriptor Find(long lid, PropertyDataType type, Guid propertySet)
```

| Parameter | Type | Description |
| --- | --- | --- |
| lid | Int64 | Long id of a property |
| type | PropertyDataType | Data type of a property |
| propertySet | Guid | PropertySet of a property |

### Return Value {#return-value-7}

[`PidLidPropertyDescriptor`](../../pidlidpropertydescriptor/) object if found in the list; otherwise null.

### See Also {#see-also-7}

* class [PidLidPropertyDescriptor](../../pidlidpropertydescriptor/)
* enum [PropertyDataType](../../propertydatatype/)
* class [KnownPropertyList](../)
* namespace [Aspose.Email.Mapi](../../knownpropertylist/)
* assembly [Aspose.Email](../../../)

---

## Find(long, Guid) {#find_1}

Finds [`PidLidPropertyDescriptor`](../../pidlidpropertydescriptor/) property in list according to required parameters This is simplified search operation without data type comparison.

```csharp
public PidLidPropertyDescriptor Find(long lid, Guid propertySet)
```

| Parameter | Type | Description |
| --- | --- | --- |
| lid | Int64 | Long id of a property |
| propertySet | Guid | PropertySet of a property |

### Return Value {#return-value-8}

[`PidLidPropertyDescriptor`](../../pidlidpropertydescriptor/) object if found in the list; otherwise null.

### See Also {#see-also-8}

* class [PidLidPropertyDescriptor](../../pidlidpropertydescriptor/)
* class [KnownPropertyList](../)
* namespace [Aspose.Email.Mapi](../../knownpropertylist/)
* assembly [Aspose.Email](../../../)
