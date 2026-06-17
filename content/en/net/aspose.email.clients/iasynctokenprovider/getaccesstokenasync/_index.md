---
title: "IAsyncTokenProvider.GetAccessTokenAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "IAsyncTokenProvider method. Gets oAuth access token"
type: docs
url: "/net/aspose.email.clients/iasynctokenprovider/getaccesstokenasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients/iasynctokenprovider/getaccesstokenasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:20:19+00:00"
---
## IAsyncTokenProvider.GetAccessTokenAsync method {#iasynctokenprovidergetaccesstokenasync-method}

Gets oAuth access token.

```csharp
public Task<OAuthToken> GetAccessTokenAsync(bool ignoreExistingToken = false, 
    CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| ignoreExistingToken | Boolean | If ignoreExistingToken is true, requests new token from a server. Otherwise behaviour is depended on whether token exists or not. If token exists and its expiration date is not expired returns current token, otherwise requests new token from a server. |
| cancellationToken | CancellationToken | The cancellation token |

### Return Value {#return-value}

Returns oAuth access token

### See Also {#see-also}

* class [OAuthToken](../../oauthtoken/)
* interface [IAsyncTokenProvider](../)
* namespace [Aspose.Email.Clients](../../iasynctokenprovider/)
* assembly [Aspose.Email](../../../)
