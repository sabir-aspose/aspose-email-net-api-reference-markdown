---
title: "AutodiscoverService.GetUsersSettings"
second_title: "Aspose.Email for .NET API Reference"
description: "AutodiscoverService method. Retrieves the specified settings for a set of users"
type: docs
url: "/net/aspose.email.clients.exchange/autodiscoverservice/getuserssettings/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange/autodiscoverservice/getuserssettings/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:01:50+00:00"
---
## AutodiscoverService.GetUsersSettings method {#autodiscoverservicegetuserssettings-method}

Retrieves the specified settings for a set of users.

```csharp
public GetUserSettingsResponseCollection GetUsersSettings(IEnumerable<string> userSmtpAddresses, 
    params UserSettingName[] userSettingNames)
```

| Parameter | Type | Description |
| --- | --- | --- |
| userSmtpAddresses | IEnumerable`1 | The SMTP addresses of the users. |
| userSettingNames | UserSettingName[] | The user setting names. |

### Return Value {#return-value}

A GetUserSettingsResponseCollection object containing the responses for each individual user.

### See Also {#see-also}

* class [GetUserSettingsResponseCollection](../../getusersettingsresponsecollection/)
* enum [UserSettingName](../../usersettingname/)
* class [AutodiscoverService](../)
* namespace [Aspose.Email.Clients.Exchange](../../autodiscoverservice/)
* assembly [Aspose.Email](../../../)
