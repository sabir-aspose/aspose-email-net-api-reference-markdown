---
title: "IMultipleServicesTokenProvider.GetAccessToken"
second_title: "Aspose.Email for .NET API Reference"
description: "IMultipleServicesTokenProvider method. Gets oAuth access token. If token exists and its expiration date is not expired returns current token otherwise requests new token from a server"
type: docs
url: "/net/aspose.email.clients/imultipleservicestokenprovider/getaccesstoken/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients/imultipleservicestokenprovider/getaccesstoken/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:20:25+00:00"
---
## GetAccessToken(string) {#getaccesstoken_1}

Gets oAuth access token. If token exists and its expiration date is not expired returns current token, otherwise requests new token from a server.

```csharp
public OAuthToken GetAccessToken(string service)
```

| Parameter | Type | Description |
| --- | --- | --- |
| service | String | Services that this access token applies to. |

### Return Value {#return-value}

Returns oAuth access token

### See Also {#see-also}

* class [OAuthToken](../../oauthtoken/)
* interface [IMultipleServicesTokenProvider](../)
* namespace [Aspose.Email.Clients](../../imultipleservicestokenprovider/)
* assembly [Aspose.Email](../../../)

---

## GetAccessToken(bool, string) {#getaccesstoken}

Gets oAuth access token.

```csharp
public OAuthToken GetAccessToken(bool ignoreExistingToken, string service)
```

| Parameter | Type | Description |
| --- | --- | --- |
| ignoreExistingToken | Boolean | If ignoreExistingToken is true, requests new token from a server. Otherwise behaviour is depended on whether token exists or not. If token exists and its expiration date is not expired returns current token, otherwise requests new token from a server. |
| service | String | Services that this access token applies to. |

### Return Value {#return-value-1}

Returns oAuth access token

### See Also {#see-also-1}

* class [OAuthToken](../../oauthtoken/)
* interface [IMultipleServicesTokenProvider](../)
* namespace [Aspose.Email.Clients](../../imultipleservicestokenprovider/)
* assembly [Aspose.Email](../../../)
