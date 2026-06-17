---
title: "IAsyncEwsClient.ListContactsAsync"
second_title: "Aspose.Email for .NET API Reference"
description: "IAsyncEwsClient method. Lists contacts located in the specified folder on server"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iasyncewsclient/listcontactsasync/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iasyncewsclient/listcontactsasync/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:57:24+00:00"
---
## IAsyncEwsClient.ListContactsAsync method {#iasyncewsclientlistcontactsasync-method}

Lists contacts located in the specified folder on server.

```csharp
public Task<IEnumerable<MapiContact>> ListContactsAsync(string folderUri, 
    IEnumerable<PropertyDescriptor> mapiProperties = null, 
    CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| folderUri | String | A folder to search contacts in. |
| mapiProperties | IEnumerable`1 | Required additional mapi properties. |
| cancellationToken | CancellationToken | The cancellation token. |

### Return Value {#return-value}

An array of read [`MapiContact`](../../../aspose.email.mapi/mapicontact/) that represents contact information.

### See Also {#see-also}

* class [MapiContact](../../../aspose.email.mapi/mapicontact/)
* class [PropertyDescriptor](../../../aspose.email.mapi/propertydescriptor/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)
