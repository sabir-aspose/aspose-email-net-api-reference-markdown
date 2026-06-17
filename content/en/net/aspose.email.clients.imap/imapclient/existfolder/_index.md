---
title: "ImapClient.ExistFolder"
second_title: "Aspose.Email for .NET API Reference"
description: "ImapClient method. Check whether this folder exists"
type: docs
url: "/net/aspose.email.clients.imap/imapclient/existfolder/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.imap/imapclient/existfolder/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:13:28+00:00"
---
## ExistFolder(string) {#existfolder_2}

Check whether this folder exists

```csharp
public bool ExistFolder(string folderName)
```

| Parameter | Type | Description |
| --- | --- | --- |
| folderName | String | Name of the folder |

### Return Value {#return-value}

Returns true if the folder is existing, otherwise returns false

### See Also {#see-also}

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ExistFolder(string, out ImapFolderInfo) {#existfolder_3}

Check whether this folder exists, extract folder info if so

```csharp
public bool ExistFolder(string folderName, out ImapFolderInfo folderInfo)
```

| Parameter | Type | Description |
| --- | --- | --- |
| folderName | String | Name of the folder |
| folderInfo | ImapFolderInfo& | Folder information |

### Return Value {#return-value-1}

Returns true if the folder is existing, otherwise returns false

### See Also {#see-also-1}

* class [ImapFolderInfo](../../imapfolderinfo/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ExistFolder(IConnection, string) {#existfolder}

Check whether this folder exists

```csharp
public bool ExistFolder(IConnection connection, string folderName)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| folderName | String | Name of the folder |

### Return Value {#return-value-2}

Returns true if the folder is existing, otherwise returns false

### See Also {#see-also-2}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ExistFolder(IConnection, string, out ImapFolderInfo) {#existfolder_1}

Check whether this folder exists, extract folder info if so

```csharp
public bool ExistFolder(IConnection connection, string folderName, out ImapFolderInfo folderInfo)
```

| Parameter | Type | Description |
| --- | --- | --- |
| connection | IConnection | Connection to a server |
| folderName | String | Name of the folder |
| folderInfo | ImapFolderInfo& | Folder information |

### Return Value {#return-value-3}

Returns true if the folder is existing, otherwise returns false

### See Also {#see-also-3}

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapFolderInfo](../../imapfolderinfo/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)
