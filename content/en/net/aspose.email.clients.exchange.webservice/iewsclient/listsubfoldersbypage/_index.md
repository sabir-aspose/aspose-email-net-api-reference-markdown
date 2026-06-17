---
title: "IEWSClient.ListSubFoldersByPage"
second_title: "Aspose.Email for .NET API Reference"
description: "IEWSClient method. Searches the specified folder in the given parent folder with paging Method supports paging"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iewsclient/listsubfoldersbypage/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iewsclient/listsubfoldersbypage/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:59:20+00:00"
---
## ListSubFoldersByPage(string, PageInfo) {#listsubfoldersbypage}

Searches the specified folder in the given parent folder with paging Method supports paging.

```csharp
public ExchangeFolderPageInfo ListSubFoldersByPage(string parentFolderUri, PageInfo page)
```

| Parameter | Type | Description |
| --- | --- | --- |
| parentFolderUri | String | A parent folder URI |
| page | PageInfo | A page info |

### Return Value {#return-value}

A [`ExchangeFolderPageInfo`](../../../aspose.email.clients.exchange/exchangefolderpageinfo/) containing the found folder if folder name is specified; otherwise, returns all subfolders

### See Also {#see-also}

* class [ExchangeFolderPageInfo](../../../aspose.email.clients.exchange/exchangefolderpageinfo/)
* class [PageInfo](../../../aspose.email.clients/pageinfo/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## ListSubFoldersByPage(string, int) {#listsubfoldersbypage_1}

Searches the specified folder in the given parent folder with paging Method supports paging. Invokes for the first time in paging cycle.

```csharp
public ExchangeFolderPageInfo ListSubFoldersByPage(string parentFolderUri, int itemsPerPage)
```

| Parameter | Type | Description |
| --- | --- | --- |
| parentFolderUri | String | A parent folder URI |
| itemsPerPage | Int32 | A number of folders in page |

### Return Value {#return-value-1}

A [`ExchangeFolderPageInfo`](../../../aspose.email.clients.exchange/exchangefolderpageinfo/) containing the found folder if folder name is specified; otherwise, returns all subfolders

### See Also {#see-also-1}

* class [ExchangeFolderPageInfo](../../../aspose.email.clients.exchange/exchangefolderpageinfo/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## ListSubFoldersByPage(string, int, int) {#listsubfoldersbypage_2}

Searches the specified folder in the given parent folder with paging Method supports paging.

```csharp
public ExchangeFolderPageInfo ListSubFoldersByPage(string parentFolderUri, int itemsPerPage, 
    int pageOffset)
```

| Parameter | Type | Description |
| --- | --- | --- |
| parentFolderUri | String | A parent folder URI |
| itemsPerPage | Int32 | A number of folders in page |
| pageOffset | Int32 | An offset of next item in view |

### Return Value {#return-value-2}

A [`ExchangeFolderPageInfo`](../../../aspose.email.clients.exchange/exchangefolderpageinfo/) containing the found folder if folder name is specified; otherwise, returns all subfolders

### See Also {#see-also-2}

* class [ExchangeFolderPageInfo](../../../aspose.email.clients.exchange/exchangefolderpageinfo/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)
