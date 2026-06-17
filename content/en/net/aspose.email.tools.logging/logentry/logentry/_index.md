---
title: "LogEntry.LogEntry"
second_title: "Aspose.Email for .NET API Reference"
description: "LogEntry constructor. Initialize a new instance of a LogEntry class"
type: docs
url: "/net/aspose.email.tools.logging/logentry/logentry/"
source_url: "https://reference.aspose.com/email/net/aspose.email.tools.logging/logentry/logentry/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:48:16+00:00"
---
## LogEntry() {#constructor}

Initialize a new instance of a [`LogEntry`](../) class.

```csharp
public LogEntry()
```

### See Also {#see-also}

* class [LogEntry](../)
* namespace [Aspose.Email.Tools.Logging](../../logentry/)
* assembly [Aspose.Email](../../../)

---

## LogEntry(string) {#constructor_5}

Initialize a new instance of a [`LogEntry`](../) class.

```csharp
public LogEntry(string message)
```

| Parameter | Type | Description |
| --- | --- | --- |
| message | String | The message. |

### See Also {#see-also-1}

* class [LogEntry](../)
* namespace [Aspose.Email.Tools.Logging](../../logentry/)
* assembly [Aspose.Email](../../../)

---

## LogEntry(string, DateTime) {#constructor_9}

Initialize a new instance of a [`LogEntry`](../) class.

```csharp
public LogEntry(string message, DateTime time)
```

| Parameter | Type | Description |
| --- | --- | --- |
| message | String | The message. |
| time | DateTime | The time. |

### See Also {#see-also-2}

* class [LogEntry](../)
* namespace [Aspose.Email.Tools.Logging](../../logentry/)
* assembly [Aspose.Email](../../../)

---

## LogEntry(string, Exception) {#constructor_10}

Initialize a new instance of a [`LogEntry`](../) class.

```csharp
public LogEntry(string message, Exception innerException)
```

| Parameter | Type | Description |
| --- | --- | --- |
| message | String | Message body to log. Value from ToString() method from message object. |
| innerException | Exception | The inner exception to log. |

### See Also {#see-also-3}

* class [LogEntry](../)
* namespace [Aspose.Email.Tools.Logging](../../logentry/)
* assembly [Aspose.Email](../../../)

---

## LogEntry(string, LogLevel) {#constructor_6}

Initialize a new instance of a [`LogEntry`](../) class.

```csharp
public LogEntry(string message, LogLevel severity)
```

| Parameter | Type | Description |
| --- | --- | --- |
| message | String | Message body to log. Value from ToString() method from message object. |
| severity | LogLevel | Log entry severity as a [`Severity`](../severity/) enumeration. (Unspecified, Information, Warning or Error). |

### See Also {#see-also-4}

* class [LogLevel](../../loglevel/)
* class [LogEntry](../)
* namespace [Aspose.Email.Tools.Logging](../../logentry/)
* assembly [Aspose.Email](../../../)

---

## LogEntry(string, Exception, LogLevel) {#constructor_11}

Initialize a new instance of a [`LogEntry`](../) class.

```csharp
public LogEntry(string message, Exception innerException, LogLevel severity)
```

| Parameter | Type | Description |
| --- | --- | --- |
| message | String | Message body to log. Value from ToString() method from message object. |
| innerException | Exception | The inner exception to log. |
| severity | LogLevel | Log entry severity as a [`Severity`](../severity/) enumeration. (Unspecified, Information, Warning or Error). |

### See Also {#see-also-5}

* class [LogLevel](../../loglevel/)
* class [LogEntry](../)
* namespace [Aspose.Email.Tools.Logging](../../logentry/)
* assembly [Aspose.Email](../../../)

---

## LogEntry(string, IDictionary<string, string>) {#constructor_8}

Create a new instance of [`LogEntry`](../) with a full set of constructor parameters

```csharp
public LogEntry(string message, IDictionary<string, string> properties)
```

| Parameter | Type | Description |
| --- | --- | --- |
| message | String | Message body to log. Value from ToString() method from message object. |
| properties | IDictionary`2 | Dictionary of key/value pairs to record. |

### See Also {#see-also-6}

* class [LogEntry](../)
* namespace [Aspose.Email.Tools.Logging](../../logentry/)
* assembly [Aspose.Email](../../../)

---

## LogEntry(byte[]) {#constructor_1}

Create a new instance of [`LogEntry`](../) with a full set of constructor parameters

```csharp
public LogEntry(byte[] binaryDataMessage)
```

| Parameter | Type | Description |
| --- | --- | --- |
| binaryDataMessage | Byte[] | Binary message body to log. |

### See Also {#see-also-7}

* class [LogEntry](../)
* namespace [Aspose.Email.Tools.Logging](../../logentry/)
* assembly [Aspose.Email](../../../)

---

## LogEntry(byte[], Encoding) {#constructor_3}

Create a new instance of [`LogEntry`](../) with a full set of constructor parameters

```csharp
public LogEntry(byte[] binaryDataMessage, Encoding messageEncoding)
```

| Parameter | Type | Description |
| --- | --- | --- |
| binaryDataMessage | Byte[] | Binary message body to log. |
| messageEncoding | Encoding | Encoding for binary message |

### See Also {#see-also-8}

* class [LogEntry](../)
* namespace [Aspose.Email.Tools.Logging](../../logentry/)
* assembly [Aspose.Email](../../../)

---

## LogEntry(byte[], IDictionary<string, string>) {#constructor_2}

Create a new instance of [`LogEntry`](../) with a full set of constructor parameters

```csharp
public LogEntry(byte[] binaryDataMessage, IDictionary<string, string> properties)
```

| Parameter | Type | Description |
| --- | --- | --- |
| binaryDataMessage | Byte[] | Binary message body to log. |
| properties | IDictionary`2 | Dictionary of key/value pairs to record. |

### See Also {#see-also-9}

* class [LogEntry](../)
* namespace [Aspose.Email.Tools.Logging](../../logentry/)
* assembly [Aspose.Email](../../../)

---

## LogEntry(byte[], Encoding, IDictionary<string, string>) {#constructor_4}

Create a new instance of [`LogEntry`](../) with a full set of constructor parameters

```csharp
public LogEntry(byte[] binaryDataMessage, Encoding messageEncoding, 
    IDictionary<string, string> properties)
```

| Parameter | Type | Description |
| --- | --- | --- |
| binaryDataMessage | Byte[] | Binary message body to log. |
| messageEncoding | Encoding | Encoding for binary message |
| properties | IDictionary`2 | Dictionary of key/value pairs to record. |

### See Also {#see-also-10}

* class [LogEntry](../)
* namespace [Aspose.Email.Tools.Logging](../../logentry/)
* assembly [Aspose.Email](../../../)

---

## LogEntry(string, LogLevel, string, int, string, IDictionary<string, string>) {#constructor_7}

Create a new instance of [`LogEntry`](../) with a full set of constructor parameters

```csharp
public LogEntry(string message, LogLevel severity, string category, int eventId, string title, 
    IDictionary<string, string> properties)
```

| Parameter | Type | Description |
| --- | --- | --- |
| message | String | Message body to log. Value from ToString() method from message object. |
| severity | LogLevel | Log entry severity as a [`Severity`](../severity/) enumeration. (Unspecified, Information, Warning or Error). |
| category | String | Category name used to route the log entry to a one or more sinks. |
| eventId | Int32 | Event number or identifier. |
| title | String | Additional description of the log entry message. |
| properties | IDictionary`2 | Dictionary of key/value pairs to record. |

### See Also {#see-also-11}

* class [LogLevel](../../loglevel/)
* class [LogEntry](../)
* namespace [Aspose.Email.Tools.Logging](../../logentry/)
* assembly [Aspose.Email](../../../)

---

## LogEntry(string, Exception, LogLevel, string, int, string, IDictionary<string, string>) {#constructor_12}

Create a new instance of [`LogEntry`](../) with a full set of constructor parameters

```csharp
public LogEntry(string message, Exception innerException, LogLevel severity, string category, 
    int eventId, string title, IDictionary<string, string> properties)
```

| Parameter | Type | Description |
| --- | --- | --- |
| message | String | Message body to log. Value from ToString() method from message object. |
| innerException | Exception | The inner exception to log. |
| severity | LogLevel | Log entry severity as a [`Severity`](../severity/) enumeration. (Unspecified, Information, Warning or Error). |
| category | String | Category name used to route the log entry to a one or more sinks. |
| eventId | Int32 | Event number or identifier. |
| title | String | Additional description of the log entry message. |
| properties | IDictionary`2 | Dictionary of key/value pairs to record. |

### See Also {#see-also-12}

* class [LogLevel](../../loglevel/)
* class [LogEntry](../)
* namespace [Aspose.Email.Tools.Logging](../../logentry/)
* assembly [Aspose.Email](../../../)
