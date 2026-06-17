---
title: "EmailClient.SupportedEncryption"
second_title: "Aspose.Email for .NET API Reference"
description: "EmailClient property. Defines the versions of SSL/TLS encryption protocols to be used. PLEASE PAY YOUR ATTENTION you may set only those versions of protocol which are supported by .net framework. IF SOME VERSIONS OF PROTOCOL ARE NOT SUPPORTED BY YOUR CURRENT VERSION OF .NET FRAMEWORK THEY WILL BE IGNORED AND SKIPPED. IT MAY LEAD TO DOWNGRADE TLS SECURITY LEVEL. IN THIS CASE EXCEPTION WONT BE GENERATED Please see EncryptionProtocols documentation for more details. Please use SetSupportedEncryptionUnsafe method if you want to set the encryption protocols without any compatibility checks. Default value is Tls Tls11 Tls12 Tls13 in case if your current version of .net framework supports these versions of TLS"
type: docs
url: "/net/aspose.email.clients/emailclient/supportedencryption/"
source_url: "https://reference.aspose.com/email/net/aspose.email.clients/emailclient/supportedencryption/"
generated_from: "online-reference"
fetched_at: "2026-06-17T06:20:03+00:00"
---
## EmailClient.SupportedEncryption property {#emailclientsupportedencryption-property}

Defines the versions of SSL/TLS encryption protocols to be used. PLEASE PAY YOUR ATTENTION, you may set only those versions of protocol, which are supported by .net framework. IF SOME VERSIONS OF PROTOCOL ARE NOT SUPPORTED BY YOUR CURRENT VERSION OF .NET FRAMEWORK, THEY WILL BE IGNORED AND SKIPPED. IT MAY LEAD TO DOWNGRADE TLS SECURITY LEVEL. IN THIS CASE EXCEPTION WON’T BE GENERATED!!! Please, see [`EncryptionProtocols`](../../../aspose.email.clients.base/encryptionprotocols/) documentation for more details. Please use [`SetSupportedEncryptionUnsafe`](../setsupportedencryptionunsafe/) method if you want to set the encryption protocols without any compatibility checks. Default value is: Tls | Tls11 | Tls12 | Tls13 (in case if your current version of .net framework supports these versions of TLS)

```csharp
public virtual EncryptionProtocols SupportedEncryption { get; set; }
```

### See Also {#see-also}

* enum [EncryptionProtocols](../../../aspose.email.clients.base/encryptionprotocols/)
* class [EmailClient](../)
* namespace [Aspose.Email.Clients](../../emailclient/)
* assembly [Aspose.Email](../../../)
