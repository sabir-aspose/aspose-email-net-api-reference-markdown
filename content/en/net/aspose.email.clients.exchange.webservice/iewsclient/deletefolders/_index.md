---
title: "IEWSClient.DeleteFolders"
second_title: "Aspose.Email for .NET API Reference"
description: "IEWSClient method. Deletes the specified folders"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iewsclient/deletefolders/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iewsclient/deletefolders/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:58:23+00:00"
---
## DeleteFolders(ExchangeFolderInfoCollection) {#deletefolders}

Deletes the specified folders

```csharp
public void DeleteFolders(ExchangeFolderInfoCollection folders)
```

| Parameter | Type | Description |
| --- | --- | --- |
| folders | ExchangeFolderInfoCollection | A [`ExchangeFolderInfoCollection`](../../../aspose.email.clients.exchange/exchangefolderinfocollection/) containing information about folders to delete |

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *folders* is `null` |

### See Also {#see-also}

* class [ExchangeFolderInfoCollection](../../../aspose.email.clients.exchange/exchangefolderinfocollection/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteFolders(StringCollection) {#deletefolders_2}

Deletes the specified folders

```csharp
public void DeleteFolders(StringCollection folderUris)
```

| Parameter | Type | Description |
| --- | --- | --- |
| folderUris | StringCollection | The folder uris |

### Exceptions {#exceptions-1}

| exception | condition |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *folderUris* is `null` |

### See Also {#see-also-1}

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteFolders(ExchangeFolderInfoCollection, bool) {#deletefolders_1}

Deletes the specified folders

```csharp
public void DeleteFolders(ExchangeFolderInfoCollection folders, bool deletePermanently)
```

| Parameter | Type | Description |
| --- | --- | --- |
| folders | ExchangeFolderInfoCollection | A [`ExchangeFolderInfoCollection`](../../../aspose.email.clients.exchange/exchangefolderinfocollection/) containing information about folders to delete |
| deletePermanently | Boolean | Indicates whether the folder should be deleted permanently or should be moved into DeletedItems folder |

### Exceptions {#exceptions-2}

| exception | condition |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *folders* is `null` |

### See Also {#see-also-2}

* class [ExchangeFolderInfoCollection](../../../aspose.email.clients.exchange/exchangefolderinfocollection/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteFolders(StringCollection, bool) {#deletefolders_3}

Deletes the folder

```csharp
public void DeleteFolders(StringCollection folderUris, bool deletePermanently)
```

| Parameter | Type | Description |
| --- | --- | --- |
| folderUris | StringCollection | The folder Uri |
| deletePermanently | Boolean | Indicates whether the folder should be deleted permanently or should be moved into DeletedItems folder |

### Exceptions {#exceptions-3}

| exception | condition |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *folderUris* is `null` |

### See Also {#see-also-3}

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)
