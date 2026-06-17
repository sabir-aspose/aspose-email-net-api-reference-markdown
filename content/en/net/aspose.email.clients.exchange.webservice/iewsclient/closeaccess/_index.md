---
title: "IEWSClient.CloseAccess"
second_title: "Aspose.Email for .NET API Reference"
description: "IEWSClient method. Closes access on the specified mailbox for the specified user"
type: docs
url: "/net/aspose.email.clients.exchange.webservice/iewsclient/closeaccess/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients.exchange.webservice/iewsclient/closeaccess/"
generated_from: "online-reference"
fetched_at: "2026-06-17T05:58:01+00:00"
---
## CloseAccess(string, string) {#closeaccess_3}

Closes access on the specified mailbox for the specified user.

```csharp
public void CloseAccess(string delegateSmtpAddress, string mailbox)
```

| Parameter | Type | Description |
| --- | --- | --- |
| delegateSmtpAddress | String | A primary smtp address of delegate user. |
| mailbox | String | A mailbox. |

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *delegateSmtpAddress* or *mailbox* is `null` or `empty`. |

### See Also {#see-also}

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## CloseAccess(ExchangeFolderUserInfo, string) {#closeaccess}

Closes access on the specified mailbox for the specified user.

```csharp
public void CloseAccess(ExchangeFolderUserInfo userInfo, string mailbox)
```

| Parameter | Type | Description |
| --- | --- | --- |
| userInfo | ExchangeFolderUserInfo | A user information. |
| mailbox | String | A mailbox. |

### Exceptions {#exceptions-1}

| exception | condition |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *userInfo* is `null`. |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *mailbox* is `null` or `empty`. |

### See Also {#see-also-1}

* class [ExchangeFolderUserInfo](../../../aspose.email.clients.exchange/exchangefolderuserinfo/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## CloseAccess(ExchangeDelegateUser, string) {#closeaccess_1}

Closes access on the specified mailbox for the specified user.

```csharp
public void CloseAccess(ExchangeDelegateUser delegateUser, string mailbox)
```

| Parameter | Type | Description |
| --- | --- | --- |
| delegateUser | ExchangeDelegateUser | A delegate user. |
| mailbox | String | A mailbox. |

### Exceptions {#exceptions-2}

| exception | condition |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *delegateUser* is `null`. |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *mailbox* is `null` or `empty`. |

### See Also {#see-also-2}

* class [ExchangeDelegateUser](../../exchangedelegateuser/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## CloseAccess(ExchangeDelegateUserCollection, string) {#closeaccess_2}

Closes access on the specified mailbox for the specified user.

```csharp
public void CloseAccess(ExchangeDelegateUserCollection delegateUsers, string mailbox)
```

| Parameter | Type | Description |
| --- | --- | --- |
| delegateUsers | ExchangeDelegateUserCollection | A delegate users. |
| mailbox | String | A mailbox. |

### Exceptions {#exceptions-3}

| exception | condition |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *delegateUsers* is `null`. |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *mailbox* is `null` or `empty`. |

### See Also {#see-also-3}

* class [ExchangeDelegateUserCollection](../../exchangedelegateusercollection/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)
