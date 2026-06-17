---
title: "AutodiscoverService.GetUserSettings"
second_title: "Aspose.Email for .NET API Reference"
description: "AutodiscoverService method. Retrieves the specified settings for single SMTP address"
type: docs
url: "/net/aspose.email.clients.exchange/autodiscoverservice/getusersettings/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange/autodiscoverservice/getusersettings/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:01:49+00:00"
---
## AutodiscoverService.GetUserSettings method {#autodiscoverservicegetusersettings-method}

Retrieves the specified settings for single SMTP address.

```csharp
public GetUserSettingsResponse GetUserSettings(string userSmtpAddress, 
    params UserSettingName[] userSettingNames)
```

| Parameter | Type | Description |
| --- | --- | --- |
| userSmtpAddress | String | The SMTP addresses of the user. |
| userSettingNames | UserSettingName[] | The user setting names. |

### Return Value {#return-value}

A UserResponse object containing the requested settings for the specified user.

## Remarks {#remarks}

This method handles will run the entire Autodiscover “discovery” algorithm and will follow address and URL redirections.

### See Also {#see-also}

* class [GetUserSettingsResponse](../../getusersettingsresponse/)
* enum [UserSettingName](../../usersettingname/)
* class [AutodiscoverService](../)
* namespace [Aspose.Email.Clients.Exchange](../../autodiscoverservice/)
* assembly [Aspose.Email](../../../)
