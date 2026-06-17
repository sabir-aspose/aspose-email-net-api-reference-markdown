---
title: "IEWSClient.CheckUserAvailability"
second_title: "Aspose.Email for .NET API Reference"
description: "IEWSClient method. Checks user availability within the specified time window"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iewsclient/checkuseravailability/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iewsclient/checkuseravailability/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:58:01+00:00"
---
## CheckUserAvailability(string, DateRange) {#checkuseravailability}

Checks user availability within the specified time window.

```csharp
public ExchangeUserAvailability CheckUserAvailability(string user, DateRange timeWindow)
```

| Parameter | Type | Description |
| --- | --- | --- |
| user | String | An user smtp address. |
| timeWindow | DateRange | A time span for the queried user’s availability. |

### Return Value {#return-value}

[`ExchangeUserAvailability`](../../exchangeuseravailability/) containing user availability information.

### See Also {#see-also}

* class [ExchangeUserAvailability](../../exchangeuseravailability/)
* class [DateRange](../../daterange/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## CheckUserAvailability(StringCollection, DateRange) {#checkuseravailability_1}

Checks users availability within the specified time window.

```csharp
public ExchangeUserAvailabilityCollection CheckUserAvailability(StringCollection users, 
    DateRange timeWindow)
```

| Parameter | Type | Description |
| --- | --- | --- |
| users | StringCollection | An users smtp addresses. |
| timeWindow | DateRange | A time span for the queried user’s availability. |

### Return Value {#return-value-1}

[`ExchangeUserAvailabilityCollection`](../../exchangeuseravailabilitycollection/) containing the users availability informaiton.

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *timeWindow* or *users* is `null`. |

### See Also {#see-also-1}

* class [ExchangeUserAvailabilityCollection](../../exchangeuseravailabilitycollection/)
* class [DateRange](../../daterange/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)
