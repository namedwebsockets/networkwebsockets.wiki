### Introduction

Network Web Sockets allow web pages and applications to create ad-hoc, full-duplex _broadcast channels_, based on Web Sockets, across the local network by requesting the same _channel name_.

A Named Web Socket Proxy, which is called a _Service Proxy_ in this document, thus performs three functions: 

* to broadcast its own _channel peers_ for a given _channel name_ across the network, 
* to discover other _channel peers_ that match its own known _channel names_ in the network, and;
* to establish communication channels between its own channel peers and other channel peers with the same _channel name_ so they can communicate directly with each other.

The result of running these functions is the creation of a _web of communication channels_ between _matching channel peers_ on the local network. 

The Network Web Sockets Proxy performs the functions defined above and creates broadcast communication channels by matching channel peers that are requesting the same channel name with each other.

You can read more generally about the Network Web Sockets project on the [project home page](https://github.com/namedwebsockets/namedwebsockets).

This page discusses the challenges faced in communicating over an untrusted local network and the solution we came up with to secure each function described above against a number of common network attack scenarios.

### The problem

While it is relatively easy to both discover and establish connections between different service peers in a local network using existing service discovery protocols, the established mechanisms do not provide any security for either the discovery process or the peer connection process. With no transport-level security or encryption of communication channels any peer can connect to any advertised network service simply by listening for any open service advertisements within the network.

Without robust security challenges or encryption it is possible for any third-party in the network to launch a [Man-in-the-Middle attack](https://en.wikipedia.org/wiki/Man-in-the-middle_attack) (MITM) against any network service operating within the local network. A third-party node needs to simply listen for any service advertisement broadcasts on the network and they can join any channel they wish as an uninvited, and possibly malicious, third-party peer.

We thus wanted to find a way to enable channel peers to both advertise themselves and discover each other securely, preventing third-party peers from eavesdropping or joining channels they are not invited to. In addition to this we wanted to find a mechanism to establish mutual identity establishment between channel peers to ensure they are not a potentially malicious third-party trying to opportunistically connect to an advertised network service's communications channel.

### The requirements

The requirements for 'Secure Local Network Service Discovery' can be split between the different functions of a _Service Proxy_ (e.g. a 'Network Web Sockets Proxy') as defined in the 'Introduction' section above.

When _advertising a channel peer_ the requirements for a _Service Proxy_ are that:

* The _channel name_ of the _channel peer_ must not be shared in [cleartext](https://simple.wikipedia.org/wiki/Cleartext) at any time over the network during the service advertisement process.
* Channel peers should be advertised in such a way that does not let uninvited third-party peers discover the identity of a channel (the _channel name_) if they are not actively searching the network for the same _channel name_ themselves.
* Channel peers should be advertised in such a way that does not let an uninvited third-party peer connect to an _advertised services URL endpoint_ without first establishing that the remote peer is authorized to connect.
* Any information sent in a service advertisement must be resistant to [rainbow-table attack](https://en.wikipedia.org/wiki/Rainbow_table), [brute-force attack](https://en.wikipedia.org/wiki/Brute-force_attack) and [replay attack](https://en.wikipedia.org/wiki/Replay_attack) to prevent unauthorized third-parties from gaming the system.

When _discovering a channel peer_ the requirements for the _Service Proxy_ are that:

* It must be possible for the _Service Proxy_ to collect _all_ service advertisements sent from other peers in the network.
* Matching channel names provided in services advertisements to locally known channel names must require the _Service Proxy_ to solve a cryptographic challenge.
* It must not be possible for a _Service Proxy_ to derive the specific _channel name_ of the service advertisement unless it also knows the _channel name_ (presumably because it is also advertising peers with that name on the network).

And finally, when _establishing a communication channel_ between peers the requirements for the _Service Proxy_ are that:

* It must mutually authenticate with the other channel peer, ensuring that both peers know the original _channel name_ and are therefore authorised to connect with each other.
* It must encrypt all communications channels between matching channel peers for the lifetime of the communications (using e.g. public-key cryptography).

### Our solution

We built our solution to this problem statement and the list of requirements on top of [Apple's multicast DNS/DNS-SD mechanism](https://en.wikipedia.org/wiki/Zero-configuration_networking) (also commonly known as 'mDNS+DNS-SD' or 'Bonjour').

We have called this solution 'Secure DNS-based Service Discovery' (DNS-SSD) and the remainder of this document is intended to introduce in detail how it works and how it fulfills the requirements included above.

#### Secure network service advertisement

When a new _channel peer_ is to be advertised in the network, we generate a _unique peer id_ and use its associated _channel name_ to generate a _channel hash_ using [bcrypt](https://en.wikipedia.org/wiki/Bcrypt).

There are a number of reasons we use bcrypt to generate this _channel hash_. Firstly, we can use any 'salt' we like when creating the bcrypt hash therefore making the resulting _channel hash_ resistant to rainbow-table attacks. Secondly, the Blowfish algorithm - which underlies the bcrypt hashing process - is computationally expensive which makes bcrypt much more resistant than other hashing algorithms against brute-force attacks.

For an example _channel name_ called `myservice` and with a randomly generated _unique peer id_ (e.g. `8206439217616170221`) and a base64-encoded version of a bcrypt-generated _channel hash_ for `myservice` (e.g. `JDJhJDEyJE0zdWYyMW54MVlrek5KSzlvQnAuemUva0xGblZJTHl2L3RuZ2YubGJMeUVDRjU0UVBpbC5P`) we create a standard DNS-SD service advertisement (in this example with a DNS-SD service type of `_nws._tcp.local.`). We then advertise this DNS-SD data toward the standard network multicast address and port as follows:

```bash
_nws._tcp.local.	10	IN	PTR	8206439217616170221._nws._tcp.local.
8206439217616170221._nws._tcp.local. 10	IN SRV	10 1 62246 MacBook.local.
MacBook.local.	10	IN	A	10.32.1.94
MacBook.local.	10	IN	AAAA	fe80::c62c:3ff:fe3d:609
8206439217616170221._nws._tcp.local. 10	IN TXT	"hash=JDJhJDEyJE0zdWYyMW54MVlrek5KSzlvQnAuemUva0xGblZJTHl2L3RuZ2YubGJMeUVDRjU0UVBpbC5P"
```

Other _Service Proxies_ in the network are then able to discover this service by searching for DNS-SD records with the target service type `_nws._tcp.local.` according to the standard procedure defined for DNS-SD.

Another peer now wishes to connect with this first peer. The requirement for these peers to connect is for them to use the same _channel name_ (i.e. `myservice`). The second peer's _Service Proxy_ will then generate its own random _unique peer id_ (e.g. `2942498593785408789`) and its own base64-encoded version of a bcrypt-generated _channel hash_ for `myservice` (e.g. `JDJhJDEyJFhWSkxPbXFTN01MRjZPUFBjamR3Ti5ua2R3aXgxVTA3bHpOTGJyVFp2eno0eWViRUpSWnFP`). Then this _Service Proxy_ advertises this _channel peer_ with the DNS-SD service advertisement toward the standard multicast DNS address and port as follows:

```bash
_nws._tcp.local.	10	IN	PTR	2942498593785408789._nws._tcp.local.
2942498593785408789._nws._tcp.local. 10	IN SRV	10 1 62451 OtherPC.local.
OtherPC.local.	10	IN	A	10.32.2.28
OtherPC.local.	10	IN	AAAA	fe80::7aca:39ff:feb4:42c1
2942498593785408789._nws._tcp.local. 10	IN TXT	"hash=JDJhJDEyJFhWSkxPbXFTN01MRjZPUFBjamR3Ti5ua2R3aXgxVTA3bHpOTGJyVFp2eno0eWViRUpSWnFP"
```

With two peers now advertising themselves via mDNS/DNS-SD within the local network we can now discover these peers from each _Service Proxy_ host. The next section describes how we resolve these secure DNS-SD advertisements back to _channel names_ which is required before they can then establish communication channels between themselves (described in the subsequent section).

#### Secure network service discovery

To discover matching peers a _Service Proxy_ must listen for secure DNS-SD service advertisements on the standard multicast DNS address and port.

In the case of Network Web Sockets, we are interested only in discovering services with a DNS-SD service type of `_nws._tcp.local.`. When we discover one of these DNS-SD advertisements (collectively known as the _DNS-SD records_) we will then attempt to resolve it against one of our own known _channel names_. The _Service Proxy_ has a set of known _channel names_ because it is advertising _channel peers_ with certain _channel names_ to the network itself.

A first _Service Proxy_ discovers a matching DNS-SD record and then parses the data in its associated DNS `TXT` record to obtain the value of the `hash` parameter contained therein. The _Service Proxy_ then base64-decodes this value to obtain the original bcrypt hash value provided by the advertised _channel peer_.

The _Service Proxy_ then attempts to match this base64-decoded hash against its own known _channel names_ using the standard bcrypt matching process. Assuming that this _Service Proxy_ has a peer that it is advertising on `myservice` then comparing the bcrypt-hash value to this string will result in a positive bcrypt key/hash match being made.

At this stage we are thus calculating the answer to the following question (written in pseudo-code):

```javascript
does service_name('myservice') match bcrypt_hash(base64_decode('JDJhJDEyJFhWSkxPbXFTN01MRjZPUFBjamR3Ti5ua2R3aXgxVTA3bHpOTGJyVFp2eno0eWViRUpSWnFP'))?
```

which will, in this example, resolve as `true` according to the standard bcrypt key/hash matching process. 

This DNS-SD record, having now been matched against a known _channel name_ by the _Service Proxy_, can now be used to establish a communications channel between the matching local and remote _channel peers_ (described in the next section).

If the result of the question above had been `false` then the _Service Proxy_ must move on to its next known _channel name_ and continue to try to resolve the DNS record's bcrypt-hash value against all of its known _channel names_. If no match is found for any of its known _channel names_ then the _Service Proxy_ must ignore this DNS-SD record.

#### Secure communications channel establishment between channel peers

Securing only the advertisement and discovery parts of our system would mean that an attacker could simply bypass the need to resolve DNS-SD records to _channel names_ it knows and proceed directly to establishing a connection with the advertised service using addressing information available within the DNS-SD record.

Therefore we must also implement a connection authentication system at each service's URL endpoint (as advertised in the DNS-SD record) to ensure that only authorized peers (i.e. peers that can prove they know the _channel name_) can establish connections with each other.

For this purpose we use a [password-authenticated key agreement](https://en.wikipedia.org/wiki/Password-authenticated_key_agreement) protocol called [TLS-SRP](https://en.wikipedia.org/wiki/TLS-SRP).

TLS-SRP has a number of benefits that make it ideal for use in our solution:

* It does not rely on Certification Authorities to be able to establish TLS sessions between peers - something which is highly valuable in a dynamic environment such as a local network and avoids users needing to generate and maintain TLS keys themselves.
* It requires _mutual_ authentication of **both parties** to ensure they both know the 'password' (i.e. the _channel name_). If either party does not know the _channel name_ of the discovered service then a TLS session can not be established between the peers. This makes the security at the communication channel equal to the security used in the service discovery process described in the previous section with both channel peer connections being 'keyed' on the same known, shared _channel name_.
* A by-product of the SRP Authentication process is the exchange of public-key information between peers. Thus we can generate and use per-session unique public keys to establish authenticated and encrypted TLS sessions for each peer connection as a result of the SRP authentication process.
* A third-party can not intercept the 'password' (i.e. the _channel name_) or the TLS key data during the TLS-SRP setup process making it robust against common network phishing attacks.

To establish a TLS-SRP based session between _channel peers_, a _Service Proxy_ will request the a DNS-SSD service's URL endpoint as derived from the originally advertised DNS-SD record (e.g. `wss://OtherPC.local.:62451`). This _Service Proxy_ must then provide the base64-encoded version of the bcrypthash originally provided in that DNS-SD `TXT` record as the SRP 'username'. It must then use the known _channel name_ (as confirmed during the discovery step described in the previous section) as the SRP 'password'.

If _both_ parties usernames and passwords are identical during the SRP authentication handshake then they will establish a TLS session between themselves based on information derived during this handshake. These two peers can now communicate freely with each other over an encrypted TLS channel that is known to be secure against any kind of network attack.

### Conclusion

Our solution makes it possible to advertise, discover and connect service peers in a network without third-parties being able to join the channel or intercept any communication between authorized peers within a channel on the network unless they know or can guess the _channel name_ that is shared between the peers.

The solution described on this page is only as secure as the _channel name_ used by both peers. Thus it is recommended that peers choose and share a suitably pseudo-random _channel name_ to use to establish communications (e.g. a 64 character random series of numbers, letters and symbols).

DNS-SSD, as described on this page, is currently implemented and has been shown to work in the [Network Web Sockets Proxy](https://github.com/namedwebsockets/namedwebsockets) project. The process described above could also theoretically be applied to any other mDNS/DNS-SD service in the future.

If you have any questions on anything discussed on this page please [file an issue](https://github.com/namedwebsockets/namedwebsockets/issues) against the main project and we can discuss further!