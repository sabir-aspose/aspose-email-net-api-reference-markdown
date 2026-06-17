---
title: "IActivityClient.StartSubscription"
second_title: "Aspose.Email for .NET API Reference"
description: "IActivityClient method. Starts a subscription to the specified content type. If a subscription to the specified content type already exists this operation is used to update the properties of an active webhook enable a webhook that was disabled because of excessive failed notifications reenable an expired webhook by specifying a later or null expiration date remove a webhook"
type: docs
url: "/net/aspose.email.clients.activity/iactivityclient/startsubscription/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.activity/iactivityclient/startsubscription/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:51:56+00:00"
---
## IActivityClient.StartSubscription method {#iactivityclientstartsubscription-method}

Starts a subscription to the specified content type. If a subscription to the specified content type already exists, this operation is used to: - update the properties of an active webhook - enable a webhook that was disabled because of excessive failed notifications - re-enable an expired webhook by specifying a later or null expiration date - remove a webhook

```csharp
public Subscription StartSubscription(string contentType, Webhook webhook)
```

| Parameter | Type | Description |
| --- | --- | --- |
| contentType | String | Indicates the content type. |
| webhook | Webhook | Indicates the configured webhook |

### Return Value {#return-value}

Subscription in current state

### See Also {#see-also}

* class [Subscription](../../subscription/)
* class [Webhook](../../webhook/)
* interface [IActivityClient](../)
* namespace [Aspose.Email.Clients.Activity](../../iactivityclient/)
* assembly [Aspose.Email](../../../)
