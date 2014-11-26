### Introduction

Named Web Sockets allow web pages and applications to create ad-hoc, full-duplex _broadcast channels_, based on Web Sockets, across the local network by requesting the same _channel name_.

A Named Web Socket Proxy, which can be generalized as a _Service Proxy_ for the sake of this document, thus performs three functions: 

* to broadcast its own _channel peers_ for a given _channel name_ across the network, 
* to discover other _channel peers_ that match its own known _channel names_ in the network, and;
* to establish communication channels between its own channel peers and other channel peers with the same _channel name_ so they can communicate directly with each other.

The result of running these functions is the creation of a _web of communication channels_ between _matching channel peers_ on the local network. 

The Named Web Sockets proxy performs the functions defined above and creates broadcast communication channels by matching channel peers that are requesting the same channel name with each other.

You can read more about generally about the Named Web Sockets project on the [project home page](https://github.com/namedwebsockets/namedwebsockets).

This page discusses the challenges faced in communicating over an untrusted local network and the solution we came up with to secure each function described above against a number of common network attack scenarios.

### The problem

While it is relatively easy to both discover and establish Web Socket connections between different channel peers in a local network using existing service discovery protocols, the established mechanisms do not require any security challenge for a peer to join a channel with a given channel name. Additionally, existing protocols do not provide any transport-level security or encryption for communication channels advertisement by channel peers.

Without robust security challenges or encryption it is possible for any third-party to launch a [Man-in-the-Middle attack](https://en.wikipedia.org/wiki/Man-in-the-middle_attack) (MITM) against any channel name or channel peer operating within the local network. A third-party node can listen for any service advertisement broadcasts on the local network and subsequently join any channel name they wish to as an uninvited, and possibly malicious, third-party channel peer.

We thus needed to find a way to enable channel peers to both advertise themselves securely and discover each other without allowing third-party peers to eavesdrop. In addition to this we needed to find a mechanism to conduct mutual authentication between channel peers to ensure they are authorized to connect with each other on the given channel name.

The solution we came up with to this problem is called '_Secure Local Network Service Discovery_' and is explained in more detail below.

### The requirements

The requirements for 'Secure Local Network Service Discovery' can be cleanly split between the different functions needed of a _Service Proxy_ (e.g. a Named Web Sockets Proxy) as defined in the 'Introduction' section above.

When _advertising a channel peer_ the requirements for a _Service Proxy_ are as follows:

* The _channel name_ of the _channel peer_ must not be shared in [cleartext](https://simple.wikipedia.org/wiki/Cleartext) at any time over the network during service advertisement.
* Channel peers should be advertised in such a way that does not let an uninvited 3rd party peer on the network discover the identity of the channel (the _channel name_) that is actually being advertised.
* Channel peers should be advertised in such a way that does not let an uninvited 3rd party peer on the network connect to the _services URL endpoint_ without establishing the identity of the remote channel peer.
* Any channel or service information sent in a service advertisment must be resistant to [rainbow-table attacks](https://en.wikipedia.org/wiki/Rainbow_table), [brute-force attacks](https://en.wikipedia.org/wiki/Brute-force_attack) and [replay attacks](https://en.wikipedia.org/wiki/Replay_attack) to prevent unauthorized third-parties from joining the channel.

When _discovering a channel peer_ the requirements for the _Service Proxy_ are as follows:

* It must be possible to collect _all_ service advertisements sent from other peers in the network.
* Matching channel names provided in services advertisements to locally known channel names must require the solving of a cryptographic challenge.

And finally, when _establishing a communication channel_ the requirements for the _Service Proxy_ are as follows:

* To mutually authenticate with the other channel peer, establishing the mutual identity of each channel peer, based on a pre-shared secret key.
* To encrypt the subsequent communications channel between the two matching channel peers for the lifetime of the communication.

### Our solution

We built our solution to these problems on top of [Apple's multicast DNS/DNS-SD mechanism](https://en.wikipedia.org/wiki/Zero-configuration_networking) (which is also commonly known as 'mDNS+DNS-SD' or 'Bonjour').

#### Secure network service advertisement

When a new _channel peer_ is to be advertised in the network, we generate a _unique peer id_ and use its associated _channel name_ to also generate a _channel hash_ using [bcrypt](https://en.wikipedia.org/wiki/Bcrypt).

There are a number of reasons we use bcrypt to generate the _channel hash_. Firstly, we can use any 'salt' we like when creating a bcrypt hash therefore making bcrypt-generated hashes resistant to rainbow-table attacks. Secondly, the Blowfish algorithm - which underlies the bcrypt hashing process - is computationally expensive making bcrypt much more resistant to brute-force attacks.

With the _unique peer id_ (e.g. `8206439217616170221`) and the base64-encoded _channel hash_ (e.g. `JDJhJDEyJE0zdWYyMW54MVlrek5KSzlvQnAuemUva0xGblZJTHl2L3RuZ2YubGJMeUVDRjU0UVBpbC5P`) that was generated from the chosen channel name (e.g. `myservice`) we create a new *secure* DNS-SD service advertisment (in this case with a Named Web Socket DNS service type of `_nws._tcp.local.`) that is advertised on the standard multicast address and port as follows:

```bash
_nws._tcp.local.	10	IN	PTR	8206439217616170221._nws._tcp.local.
8206439217616170221._nws._tcp.local. 10	IN SRV	10 1 62246 MacBook.local.
MacBook.local.	10	IN	A	10.32.1.94
MacBook.local.	10	IN	AAAA	fe80::c62c:3ff:fe3d:609
8206439217616170221._nws._tcp.local. 10	IN TXT	"hash=JDJhJDEyJE0zdWYyMW54MVlrek5KSzlvQnAuemUva0xGblZJTHl2L3RuZ2YubGJMeUVDRjU0UVBpbC5P"
```

This service advertisement can be sent across the network and other _Service Proxies_ are able to discover this service by searching for DNS-SD services of type `_nws._tcp.local.` within the local network.

Another peer now wishes to connect with this first peer using the same _channel name_ as the first peer. This peer will select the same _channel name_ as the first peer (i.e. `myservice`). Its _Service Proxy_ will then generate its own _unique peer id_ (e.g. `2942498593785408789`) and its own base64-encoded _channel hash_ (e.g. `JDJhJDEyJFhWSkxPbXFTN01MRjZPUFBjamR3Ti5ua2R3aXgxVTA3bHpOTGJyVFp2eno0eWViRUpSWnFP`) that was generated from the _channel name_ (e.g. `myservice`). Then this _Service Proxy_ advertises this _channel peer_ with a _secure_ DNS-SD service advertisement on the standard multicast DNS address and port as follows:

```bash
_nws._tcp.local.	10	IN	PTR	2942498593785408789._nws._tcp.local.
2942498593785408789._nws._tcp.local. 10	IN SRV	10 1 62451 OtherPC.local.
OtherPC.local.	10	IN	A	10.32.2.28
OtherPC.local.	10	IN	AAAA	fe80::7aca:39ff:feb4:42c1
2942498593785408789._nws._tcp.local. 10	IN TXT	"hash=JDJhJDEyJFhWSkxPbXFTN01MRjZPUFBjamR3Ti5ua2R3aXgxVTA3bHpOTGJyVFp2eno0eWViRUpSWnFP"
```

With peers now advertising themselves via a _secure_ DNS-SD service advertisement in the local network we can now discover these peers and match up service advertisements

#### Secure network service discovery

To discover matching peers a _Service Proxy_ listens for secure DNS-SD service advertisement on the standard multicast DNS address and port.

In the case of Named Web Sockets, we are only interested in processing services of type `_nws._tcp.local.` and so when we discover one of these secure DNS-SD service advertisement messages we then try to resolve it using one of our own known _channel names_.

If the first _Service Proxy_ above discovers the second secure DNS-SD service advertisement as shown above it will then parse the associated DNS-SD `TXT` record to obtain the `hash` value provided. It then base64-decodes this value to obtain the original bcrypt hash for the service advertisement.

This _Service Proxy_ then attempts to match this base64-decoded hash against its own known _channel names_. Assuming that this _Service Proxy_ has a peer that is advertising on `myservice` then comparing the bcrypt-hash value to this string should result in a positive match being made.

We are thus calculating an answer to the following question (in pseudo-code):

```javascript
does service_name('myservice') match bcrypt_hash('JDJhJDEyJFhWSkxPbXFTN01MRjZPUFBjamR3Ti5ua2R3aXgxVTA3bHpOTGJyVFp2eno0eWViRUpSWnFP')?
```

which will, in this example, resolve as `true`. If the result has been `false` the _Service Proxy_ should move on to the next known _channel name_ and try to resolve the bcrypt-hash against that channel name. If no match is found, then the _Service Proxy_ should ignore this service advertisement.

The service advertisment, having now been matched against a known _channel name_ in the _Service Proxy_, can now be used to establish a communications channel between the matching local and remote _channel peers_.

#### Secure communications channel establishment between authorized peers

Securing only the advertisement part of the system would mean that an attacker could simply bypass the need to resolve service to a known _channel name_ from the _channel hash_ provided in a DNS-SD service advertisement and proceed directly to establishing a communications channel using other information provided in a DNS-SD service advertisement.

Therefore we must also implement an authentication system at the service's URL endpoint to ensure only authorized peers can establish communications channels.

For this purpose we use a [password-authenticated key agreement](https://en.wikipedia.org/wiki/Password-authenticated_key_agreement) protocol called [TLS-SRP](https://en.wikipedia.org/wiki/TLS-SRP) using with the known _channel name_ derived in the previous section acting as the pre-shared password between the peers.

TLS-SRP has a number of benefits that make it ideal for use in our solution:

* It does not rely on Certification Authorities to establish a TLS session - something which is highly valuable in a dynamic environment such as a local network.
* It requires mutual authentication to ensure both parties know the password (i.e. the _channel name_). If either party does not know the _channel name_ of the discovered service then a TLS session cannot be established. This makes the communication channel security equal to the security used in the service discovery process described in the previous section.
* The byproduct of TLS-SRP Authentication is the exchange of each parties public-key with the other. This enable us to then use these keys to establish a authenticated and encrypted TLS session between the two parties.
* A third-party can not intercept the 'password' (i.e. the _channel name_) or the TLS key data thus making it secure against Man-in-the-Middle attacks.

To establish a TLS-SRP based session, the _Service Proxy_ requests the service's URL endpoint as derived from the resolved DNS-SD Service Advertisement (e.g. `wss://10.32.2.28:62451`). The _Service Proxy_ uses the base64-encoded bcrypt hash value (from the DNS-SD service advertisement) as the SRP 'username' and the resolved _channel name_ as the SRP 'password'.

If both parties SRP username and password match then a TLS session is established between the peers. The peers can now communicate with each other in this encrypted channel that is secure against MITM attacks.

### Conclusion

Our solution makes it possible to advertise, discover and connect  matching peers in a network without unauthorized third-parties being able to join the channel or intercept any communication between peers within the channel.

This solution meets all the requirements we originally set out for solving this problem.

The process above could also be used to secure the advertisement, discovery and establishment of communications channels between _any_ mDNS/DNS-SD based service type both now and in the future.

If you have any questions on anything discussed on this page please [file an issue](https://github.com/namedwebsockets/namedwebsockets/issues) against the main project and we can discuss further!