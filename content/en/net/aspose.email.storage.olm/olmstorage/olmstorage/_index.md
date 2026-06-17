---
title: "OlmStorage.OlmStorage"
second_title: "Aspose.Email for .NET API Reference"
description: "OlmStorage constructor. Initializes a new instance of the OlmStorage class. Allows setting a callback method for handling exceptions that occur during OLM storage traversal"
type: docs
url: "/net/aspose.email.storage.olm/olmstorage/olmstorage/"
source_url: "https://reference.aspose.com/email/net/aspose.email.storage.olm/olmstorage/olmstorage/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:45:12+00:00"
---
## OlmStorage(TraversalExceptionsCallback) {#constructor}

Initializes a new instance of the [`OlmStorage`](../) class. Allows setting a callback method for handling exceptions that occur during OLM storage traversal.

```csharp
public OlmStorage(TraversalExceptionsCallback callback)
```

| Parameter | Type | Description |
| --- | --- | --- |
| callback | TraversalExceptionsCallback | The exception callback. |

### See Also {#see-also}

* delegate [TraversalExceptionsCallback](../../../aspose.email.exceptions/traversalexceptionscallback/)
* class [OlmStorage](../)
* namespace [Aspose.Email.Storage.Olm](../../olmstorage/)
* assembly [Aspose.Email](../../../)

---

## OlmStorage(string) {#constructor_2}

Initializes a new instance of the [`OlmStorage`](../) class.

```csharp
public OlmStorage(string fileName)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fileName | String | OLM file name. |

### Return Value {#return-value}

Returns an OlmStorage instance which is loaded from the specified file.

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| ArgumentNullException | throws if file name is null or empty |

### See Also {#see-also-1}

* class [OlmStorage](../)
* namespace [Aspose.Email.Storage.Olm](../../olmstorage/)
* assembly [Aspose.Email](../../../)

---

## OlmStorage(Stream) {#constructor_1}

Initializes a new instance of the [`OlmStorage`](../) class.

```csharp
public OlmStorage(Stream stream)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | Stream | Source stream Stream with OLM storage data. |

### Return Value {#return-value-1}

Returns an OlmStorage instance which is loaded from the specified stream.

### Exceptions {#exceptions-1}

| exception | condition |
| --- | --- |
| ArgumentNullException | throws if stream is null |

### See Also {#see-also-2}

* class [OlmStorage](../)
* namespace [Aspose.Email.Storage.Olm](../../olmstorage/)
* assembly [Aspose.Email](../../../)
