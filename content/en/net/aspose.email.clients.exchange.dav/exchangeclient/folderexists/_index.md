---
title: "ExchangeClient.FolderExists"
second_title: "Aspose.Email for .NET API Reference"
description: "ExchangeClient method. Checks whether the specified folder exists"
type: docs
url: "/net/aspose.email.clients.exchange.dav/exchangeclient/folderexists/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.dav/exchangeclient/folderexists/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:54:11+00:00"
---
## FolderExists(string, string) {#folderexists}

Checks whether the specified folder exists.

```csharp
public bool FolderExists(string parentFolderUri, string folderName)
```

| Parameter | Type | Description |
| --- | --- | --- |
| parentFolderUri | String | An uri of parent folder. |
| folderName | String | A folder name. |

### Return Value {#return-value}

`true` if the specified folder exists in the specified parent folder; otherwise, `false`.

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *parentFolderUri* or *folderName* is `null` or `empty` |

### See Also {#see-also}

* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)

---

## FolderExists(string, string, out ExchangeFolderInfo) {#folderexists_1}

Checks whether the specified folder exists.

```csharp
public bool FolderExists(string parentFolderUri, string folderName, out ExchangeFolderInfo folder)
```

| Parameter | Type | Description |
| --- | --- | --- |
| parentFolderUri | String | An uri of parent folder. |
| folderName | String | A folder name. |
| folder | ExchangeFolderInfo& | A [`ExchangeFolderInfo`](../../../aspose.email.clients.exchange/exchangefolderinfo/) that represents the found folder information, if folder exists. |

### Return Value {#return-value-1}

`true` if the specified folder exists in the specified parent folder; otherwise, `false`.

### Exceptions {#exceptions-1}

| exception | condition |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *parentFolderUri* or *folderName* is `null` or `empty` |

### See Also {#see-also-1}

* class [ExchangeFolderInfo](../../../aspose.email.clients.exchange/exchangefolderinfo/)
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)
