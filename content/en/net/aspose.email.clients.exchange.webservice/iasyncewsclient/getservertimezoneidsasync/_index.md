---
title: "IAsyncEwsClient.GetServerTimeZoneIdsAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "IAsyncEwsClient method. The GetServerTimeZoneIds returns information from time zone id that are available on an Exchange server"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iasyncewsclient/getservertimezoneidsasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iasyncewsclient/getservertimezoneidsasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:57:20+00:00"
---
## IAsyncEwsClient.GetServerTimeZoneIdsAsync method {#iasyncewsclientgetservertimezoneidsasync-method}

The GetServerTimeZoneIds returns information from time zone id that are available on an Exchange server.

```csharp
public Task<string[]> GetServerTimeZoneIdsAsync(IEnumerable<string> timeZoneIds, 
    CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| timeZoneIds | IEnumerable`1 | Identifiers of time zones for checking existence on the server. |
| cancellationToken | CancellationToken | The cancellation token. |

### Return Value {#return-value}

Returns an array of time zone id that are available on an Exchange server.

### See Also {#see-also}

* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)
