---
title: "TokenProvider.GetAccessToken"
second_title: "Aspose.Email for .NET API Reference"
description: "TokenProvider method. Gets oAuth access token. If token exists and its expiration date is not expired returns current token otherwise requests new token from a server"
type: docs
url: "/net/aspose.email.clients/tokenprovider/getaccesstoken/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients/tokenprovider/getaccesstoken/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:21:28+00:00"
---
## GetAccessToken() {#getaccesstoken}

Gets oAuth access token. If token exists and its expiration date is not expired returns current token, otherwise requests new token from a server.

```csharp
public virtual OAuthToken GetAccessToken()
```

### Return Value {#return-value}

Returns oAuth access token

### See Also {#see-also}

* class [OAuthToken](../../oauthtoken/)
* class [TokenProvider](../)
* namespace [Aspose.Email.Clients](../../tokenprovider/)
* assembly [Aspose.Email](../../../)

---

## GetAccessToken(bool) {#getaccesstoken_1}

Gets oAuth access token.

```csharp
public virtual OAuthToken GetAccessToken(bool ignoreExistingToken)
```

| Parameter | Type | Description |
| --- | --- | --- |
| ignoreExistingToken | Boolean | If ignoreExistingToken is true, requests new token from a server. Otherwise behaviour is depended on whether token exists or not. If token exists and its expiration date is not expired returns current token, otherwise requests new token from a server. |

### Return Value {#return-value-1}

Returns oAuth access token

### See Also {#see-also-1}

* class [OAuthToken](../../oauthtoken/)
* class [TokenProvider](../)
* namespace [Aspose.Email.Clients](../../tokenprovider/)
* assembly [Aspose.Email](../../../)
