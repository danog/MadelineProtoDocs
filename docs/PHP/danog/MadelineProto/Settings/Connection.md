---
title: "danog\\MadelineProto\\Settings\\Connection: Connection settings."
description: ""
image: "https://docs.madelineproto.xyz/favicons/android-chrome-256x256.png"
parent: "MadelineProto API"

---
# `danog\MadelineProto\Settings\Connection`
[Back to index](../../../index.html)

> Author: Daniil Gentili <daniil@daniil.it>  
  

Connection settings.  




## Method list:
* [`__construct()`](#__construct)
* [`init(): void`](#init)
* [`getProtocol(): string`](#getProtocol)
* [`setProtocol(class-string<\danog\MadelineProto\Stream\MTProtoBufferInterface> $protocol): \danog\MadelineProto\Settings\Connection`](#setProtocol)
* [`getIpv6(): bool`](#getIpv6)
* [`setIpv6(bool $ipv6): \danog\MadelineProto\Settings\Connection`](#setIpv6)
* [`getSslDomain(): string`](#getSslDomain)
* [`setSslDomain(string $sslDomain): \danog\MadelineProto\Settings\Connection`](#setSslDomain)
* [`getSslSubdomains(): array`](#getSslSubdomains)
* [`setSslSubdomains(array $sslSubdomains): \danog\MadelineProto\Settings\Connection`](#setSslSubdomains)
* [`getMaxMediaSocketCount(): int`](#getMaxMediaSocketCount)
* [`setMaxMediaSocketCount(int $maxMediaSocketCount): \danog\MadelineProto\Settings\Connection`](#setMaxMediaSocketCount)
* [`getProxies(): array<class-string<\danog\MadelineProto\Stream\StreamInterface>, array>`](#getProxies)
* [`addProxy(class-string<\danog\MadelineProto\Stream\StreamInterface> $proxy, array $extra = []): \danog\MadelineProto\Settings\Connection`](#addProxy)
* [`setProxies(array<class-string<\danog\MadelineProto\Stream\StreamInterface>, list<array>> $proxies): \danog\MadelineProto\Settings\Connection`](#setProxies)
* [`clearProxies(): \danog\MadelineProto\Settings\Connection`](#clearProxies)
* [`removeProxy(string $proxy, array $extra): \danog\MadelineProto\Settings\Connection`](#removeProxy)
* [`getObfuscated(): bool`](#getObfuscated)
* [`setObfuscated(bool $obfuscated): \danog\MadelineProto\Settings\Connection`](#setObfuscated)
* [`getTestMode(): bool`](#getTestMode)
* [`setTestMode(bool $testMode): \danog\MadelineProto\Settings\Connection`](#setTestMode)
* [`getTransport(): class-string<\danog\MadelineProto\Stream\RawStreamInterface>`](#getTransport)
* [`setTransport(class-string<\danog\MadelineProto\Stream\RawStreamInterface> $transport): \danog\MadelineProto\Settings\Connection`](#setTransport)
* [`getRetry(): bool`](#getRetry)
* [`setRetry(bool $retry): \danog\MadelineProto\Settings\Connection`](#setRetry)
* [`getDirectFallback(): bool`](#getDirectFallback)
* [`setDirectFallback(bool $directFallback): \danog\MadelineProto\Settings\Connection`](#setDirectFallback)
* [`getTimeout(): float`](#getTimeout)
* [`setTimeout(float $timeout): \danog\MadelineProto\Settings\Connection`](#setTimeout)
* [`getPingInterval(): int`](#getPingInterval)
* [`setPingInterval(int $pingInterval): \danog\MadelineProto\Settings\Connection`](#setPingInterval)
* [`getUseDoH(): bool`](#getUseDoH)
* [`setUseDoH(bool $useDoH): \danog\MadelineProto\Settings\Connection`](#setUseDoH)
* [`getBindTo(): ?string`](#getBindTo)
* [`setBindTo((null|string) $bindTo): \danog\MadelineProto\Settings\Connection`](#setBindTo)
* [`getDcList(): array{ipv4: array<int, array{ip_address: string, port: int, tcpo_only: bool}>, ipv6: array<int, array{ip_address: string, port: int, tcpo_only: bool}>}`](#getDcList)
* [`setDcList(array<(ipv4|ipv6), array<int, array{ip_address: string, port: int, tcpo_only?: bool}>> $dcList): \danog\MadelineProto\Settings\Connection`](#setDcList)
* [`getTestDcList(): array{ipv4: array<int, array{ip_address: string, port: int, tcpo_only: bool}>, ipv6: array<int, array{ip_address: string, port: int, tcpo_only: bool}>}`](#getTestDcList)
* [`setTestDcList(array<(ipv4|ipv6), array<int, array{ip_address: string, port: int, tcpo_only?: bool}>> $testDcList): \danog\MadelineProto\Settings\Connection`](#setTestDcList)
* [`getRsaKeys(): array`](#getRsaKeys)
* [`setRsaKeys(array $rsaKeys): \danog\MadelineProto\Settings\Connection`](#setRsaKeys)
* [`getTestRsaKeys(): array`](#getTestRsaKeys)
* [`setTestRsaKeys(array $testRsaKeys): \danog\MadelineProto\Settings\Connection`](#setTestRsaKeys)

## Methods:
### <a name="__construct"></a> `__construct()`





### <a name="init"></a> `init(): void`





### <a name="getProtocol"></a> `getProtocol(): string`

Get protocol identifier.



### <a name="setProtocol"></a> `setProtocol(class-string<\danog\MadelineProto\Stream\MTProtoBufferInterface> $protocol): \danog\MadelineProto\Settings\Connection`

Set protocol identifier.
  
Available MTProto transport protocols (smaller overhead is better):  
  
`\danog\MadelineProto\Stream\MTProtoTransport\AbridgedStream`: Lightest protocol available  
Overhead: Very small  
Minimum envelope length: 1 byte (length)  
Maximum envelope length: 4 bytes (length)  
  
`\danog\MadelineProto\Stream\MTProtoTransport\IntermediateStream`: I guess they like having multiple protocols  
Overhead: small  
Minimum envelope length: 4 bytes (length)  
Maximum envelope length: 4 bytes (length)  
  
`\danog\MadelineProto\Stream\MTProtoTransport\IntermediatePaddedStream`: Padded version of the intermediate protocol, to use with obfuscation enabled to bypass ISP blocks  
Overhead: small-medium  
Minimum envelope length: random  
Maximum envelope length: random  
  
`\danog\MadelineProto\Stream\MTProtoTransport\FullStream`: The basic MTProto transport protocol  
Overhead: medium  
Minimum envelope length: 12 bytes (length+seqno+crc)  
Maximum envelope length: 12 bytes (length+seqno+crc)  
Pros:  
Initial integrity check with crc32  
Transport sequence number check  
  
Cons:  
Initial integrity check with crc32 is not that useful since the TCP protocol already uses it internally  
Transport sequence number check is also not that useful since transport sequence numbers are not encrypted and thus cannot be used to avoid replay attacks, and MadelineProto already uses MTProto sequence numbers and message ids for that.  
  
`\danog\MadelineProto\Stream\MTProtoTransport\HttpStream`: MTProto over HTTP for browsers and webhosts  
Overhead: medium  
Pros:  
Can be used on restricted webhosts or browsers  
Cons:  
Very big envelope length  
  
`\danog\MadelineProto\Stream\MTProtoTransport\HttpsStream`: MTProto over HTTPS for browsers and webhosts, very secure  
Overhead: high  
Pros:  
Can be used on restricted webhosts or browsers  
Provides an additional layer of security by trasmitting data over TLS  
Integrity checks with HMAC built into TLS  
Sequence number checks built into TLS  
Cons:  
Very big envelope length  
Requires an additional round of encryption  


Parameters:

* `$protocol`: `class-string<\danog\MadelineProto\Stream\MTProtoBufferInterface>` Protocol identifier  


#### See also: 
* `\danog\MadelineProto\Stream\MTProtoBufferInterface`




### <a name="getIpv6"></a> `getIpv6(): bool`

Get whether to use ipv6.



### <a name="setIpv6"></a> `setIpv6(bool $ipv6): \danog\MadelineProto\Settings\Connection`

Set whether to use ipv6.


Parameters:

* `$ipv6`: `bool` Whether to use ipv6  



### <a name="getSslDomain"></a> `getSslDomain(): string`

Get the domain of the web servers for the https protocol and the TLS websocket transport.



### <a name="setSslDomain"></a> `setSslDomain(string $sslDomain): \danog\MadelineProto\Settings\Connection`

Set the domain of the web servers for the https protocol and the TLS websocket transport (web.telegram.org by default): DC N is reached at {subdomain of DC N}.{domain}, see setSslSubdomains().


Parameters:

* `$sslDomain`: `string` Domain  



### <a name="getSslSubdomains"></a> `getSslSubdomains(): array`

Get subdomains of web.telegram.org for https protocol.



### <a name="setSslSubdomains"></a> `setSslSubdomains(array $sslSubdomains): \danog\MadelineProto\Settings\Connection`

Set subdomains of web.telegram.org for https protocol.
  
An empty array disables the https protocol (also tried when the other connections fail, see setRetry()) and the TLS websocket transport: do that when connecting to a private server without web servers, see setDcList().  


Parameters:

* `$sslSubdomains`: `array` Subdomains of web.telegram.org for https protocol.  



### <a name="getMaxMediaSocketCount"></a> `getMaxMediaSocketCount(): int`

Get maximum media socket count.



### <a name="setMaxMediaSocketCount"></a> `setMaxMediaSocketCount(int $maxMediaSocketCount): \danog\MadelineProto\Settings\Connection`

Set maximum media socket count.


Parameters:

* `$maxMediaSocketCount`: `int` Maximum media socket count.  



### <a name="getProxies"></a> `getProxies(): array<class-string<\danog\MadelineProto\Stream\StreamInterface>, array>`

Get proxy identifiers.


#### See also: 
* `\danog\MadelineProto\Stream\StreamInterface`




### <a name="addProxy"></a> `addProxy(class-string<\danog\MadelineProto\Stream\StreamInterface> $proxy, array $extra = []): \danog\MadelineProto\Settings\Connection`

Add proxy identifier to list, one of:.
  
`\danog\MadelineProto\Stream\MTProtoTransport\ObfuscatedStream::class`  
`\danog\MadelineProto\Stream\Proxy\HttpProxy::class`  
`\danog\MadelineProto\Stream\Proxy\SocksProxy::class`  


Parameters:

* `$proxy`: `class-string<\danog\MadelineProto\Stream\StreamInterface>` Proxy identifier  
* `$extra`: `array` Extra  


#### See also: 
* `\danog\MadelineProto\Stream\StreamInterface`




### <a name="setProxies"></a> `setProxies(array<class-string<\danog\MadelineProto\Stream\StreamInterface>, list<array>> $proxies): \danog\MadelineProto\Settings\Connection`

Set proxies.
  
The key must be one of:  
  
`\danog\MadelineProto\Stream\MTProtoTransport\ObfuscatedStream::class`  
`\danog\MadelineProto\Stream\Proxy\HttpProxy::class`  
`\danog\MadelineProto\Stream\Proxy\SocksProxy::class`  
  
The value must be a list of extra (URI, username, password) for that proxy.  


Parameters:

* `$proxies`: `array<class-string<\danog\MadelineProto\Stream\StreamInterface>, list<array>>` Proxies  


#### See also: 
* `\danog\MadelineProto\Stream\StreamInterface`




### <a name="clearProxies"></a> `clearProxies(): \danog\MadelineProto\Settings\Connection`

Clear proxies.



### <a name="removeProxy"></a> `removeProxy(string $proxy, array $extra): \danog\MadelineProto\Settings\Connection`

Remove specific proxy pair.


Parameters:

* `$proxy`: `string`   
* `$extra`: `array`   



### <a name="getObfuscated"></a> `getObfuscated(): bool`

Get whether to use the obfuscated protocol: useful to bypass ISP blocks.



### <a name="setObfuscated"></a> `setObfuscated(bool $obfuscated): \danog\MadelineProto\Settings\Connection`

Set whether to use the obfuscated protocol: useful to bypass ISP blocks.


Parameters:

* `$obfuscated`: `bool` Whether to use the obfuscated protocol.  



### <a name="getTestMode"></a> `getTestMode(): bool`

Get whether we're in test mode.



### <a name="setTestMode"></a> `setTestMode(bool $testMode): \danog\MadelineProto\Settings\Connection`

Set whether we're in test mode.


Parameters:

* `$testMode`: `bool` Whether we're in test mode.  



### <a name="getTransport"></a> `getTransport(): class-string<\danog\MadelineProto\Stream\RawStreamInterface>`

Get transport identifier.


#### See also: 
* `\danog\MadelineProto\Stream\RawStreamInterface`




### <a name="setTransport"></a> `setTransport(class-string<\danog\MadelineProto\Stream\RawStreamInterface> $transport): \danog\MadelineProto\Settings\Connection`

Sets the transport protocol to use when connecting to telegram.
Not supported by HTTP and HTTPS protocols, obfuscation must be enabled.  
  
`danog\MadelineProto\Stream\Transport`: Default TCP transport  
`danog\MadelineProto\Stream\WsTransport`: Plain websocket transport  
`danog\MadelineProto\Stream\WssTransport`: TLS websocket transport  


Parameters:

* `$transport`: `class-string<\danog\MadelineProto\Stream\RawStreamInterface>` Transport identifier.  


#### See also: 
* `\danog\MadelineProto\Stream\RawStreamInterface`




### <a name="getRetry"></a> `getRetry(): bool`

Get whether to retry connection.



### <a name="setRetry"></a> `setRetry(bool $retry): \danog\MadelineProto\Settings\Connection`

Set whether to retry connection.


Parameters:

* `$retry`: `bool` Whether to retry connection.  



### <a name="getDirectFallback"></a> `getDirectFallback(): bool`

Get whether to connect directly when the proxies fail.



### <a name="setDirectFallback"></a> `setDirectFallback(bool $directFallback): \danog\MadelineProto\Settings\Connection`

Set whether to connect directly (without the proxies) when the proxies fail.
  
Off by default: when proxies are set, Telegram and the URLs requested over HTTP are only ever  
reached through them.  


Parameters:

* `$directFallback`: `bool` Whether to connect directly when the proxies fail.  



### <a name="getTimeout"></a> `getTimeout(): float`

Get connection timeout.



### <a name="setTimeout"></a> `setTimeout(float $timeout): \danog\MadelineProto\Settings\Connection`

Set connection timeout.


Parameters:

* `$timeout`: `float` Connection timeout.  



### <a name="getPingInterval"></a> `getPingInterval(): int`

Get ping interval.



### <a name="setPingInterval"></a> `setPingInterval(int $pingInterval): \danog\MadelineProto\Settings\Connection`

Set ping interval.


Parameters:

* `$pingInterval`: `int` Ping interval  



### <a name="getUseDoH"></a> `getUseDoH(): bool`

Get whether to use DNS over HTTPS.



### <a name="setUseDoH"></a> `setUseDoH(bool $useDoH): \danog\MadelineProto\Settings\Connection`

Set whether to use DNS over HTTPS.


Parameters:

* `$useDoH`: `bool` Whether to use DNS over HTTPS  



### <a name="getBindTo"></a> `getBindTo(): ?string`

Get bind on specific address and port.



### <a name="setBindTo"></a> `setBindTo((null|string) $bindTo): \danog\MadelineProto\Settings\Connection`

Set bind on specific address and port.


Parameters:

* `$bindTo`: `(null|string)` Bind on specific address and port.  



### <a name="getDcList"></a> `getDcList(): array{ipv4: array<int, array{ip_address: string, port: int, tcpo_only: bool}>, ipv6: array<int, array{ip_address: string, port: int, tcpo_only: bool}>}`

Get the initial DC list.



### <a name="setDcList"></a> `setDcList(array<(ipv4|ipv6), array<int, array{ip_address: string, port: int, tcpo_only?: bool}>> $dcList): \danog\MadelineProto\Settings\Connection`

Set the initial DC list: the addresses MadelineProto connects to before getting the full DC list from the server (help.getConfig), which replaces it.
  
Use it, along with setRsaKeys(), to connect to a private server (a teamgram-server deployment, for example): the DC list returned by its help.getConfig is then used.  
Also call setSslSubdomains([]) (or point setSslDomain() to its web servers), otherwise the https fallback connects to Telegram's web servers.  
  
The DC list is stored in the session: when this setting changes, the stored DC list is reset to it on the next start.  
The authorization keys of the session are kept, so use a new session to switch to another server.  
  
Format, by IP version and DC ID (negative for media DCs):  
  
```php  
[  
    'ipv4' => [  
        2 => ['ip_address' => '192.0.2.1', 'port' => 443],  
    ],  
    'ipv6' => [  
        2 => ['ip_address' => '2001:db8::1', 'port' => 443],  
    ],  
]  
```  
  
The ipv6 list may be omitted (then don't enable setIpv6()), and each DC may also specify `'tcpo_only' => true` to only connect with the obfuscated protocol.  
The IPv4 addresses may also be hostnames.  
Before logging in, MadelineProto uses the first DC of the list (of the IP version chosen with setIpv6()).  


Parameters:

* `$dcList`: `array<(ipv4|ipv6), array<int, array{ip_address: string, port: int, tcpo_only?: bool}>>` DC list, the DC IDs must be between 1 and 10000.  


#### See also: 
* `ipv4`
* `ipv6`




### <a name="getTestDcList"></a> `getTestDcList(): array{ipv4: array<int, array{ip_address: string, port: int, tcpo_only: bool}>, ipv6: array<int, array{ip_address: string, port: int, tcpo_only: bool}>}`

Get the initial test DC list.



### <a name="setTestDcList"></a> `setTestDcList(array<(ipv4|ipv6), array<int, array{ip_address: string, port: int, tcpo_only?: bool}>> $testDcList): \danog\MadelineProto\Settings\Connection`

Set the initial test DC list, used in test mode (see setTestMode()), in the format of setDcList().
  
MadelineProto numbers the test DCs from 10001 (DC 2 is 10002): in test mode, it adds 10000 to the IDs of the DCs returned by help.getConfig.  


Parameters:

* `$testDcList`: `array<(ipv4|ipv6), array<int, array{ip_address: string, port: int, tcpo_only?: bool}>>` Test DC list, the DC IDs must be above 10000.  


#### See also: 
* `ipv4`
* `ipv6`




### <a name="getRsaKeys"></a> `getRsaKeys(): array`

Get RSA keys.



### <a name="setRsaKeys"></a> `setRsaKeys(array $rsaKeys): \danog\MadelineProto\Settings\Connection`

Set RSA keys.


Parameters:

* `$rsaKeys`: `array` RSA keys  



### <a name="getTestRsaKeys"></a> `getTestRsaKeys(): array`

Get test RSA keys.



### <a name="setTestRsaKeys"></a> `setTestRsaKeys(array $testRsaKeys): \danog\MadelineProto\Settings\Connection`

Set test RSA keys.


Parameters:

* `$testRsaKeys`: `array` Test RSA keys  



---
Generated by [danog/phpdoc](https://phpdoc.daniil.it)
