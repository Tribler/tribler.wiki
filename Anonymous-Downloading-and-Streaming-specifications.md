# Specification of Tribler Anonymity

We offer Tor-like onion routing and privacy protection. We use self-organisation (without servers) in academically-pure P2P style.

#### TOR-like onion routing and privacy protection
We have implemented the [main parts of the Tor wire protocol within Tribler](https://github.com/Devristo/tribler/blob/dc5da5889debb612a1e032c4a01ae4b3d3a0ad21/Tribler/community/anontunnel/conversion.py#L50). Instead of the TCP protocol that Tor uses we we use the UDP protocol, in order to be able to do NAT traversal. We have created our own network using this TOR variant, our code is not compatible with normal Tor. We use UDP-based end-to-end congestion control. Having hop-by-hop congestion control is [one of the key reasons why Tor is slow](https://www.torproject.org/press/presskit/2009-03-11-performance.pdf). Essential part of our work is that everybody who downloads anonymously also becomes a relay. Our work brings the Bittorrent tit-for-tat idea to darknets. You help other become anonymous to get your own privacy. 

**Weakness**: we do *not* offer the same level of anonymity as Tor, decentralization weakens security.

Disclaimer: Tribler is produced independently from the Tor® anonymity software and carries no guarantee from The Tor Project about quality, suitability or anything else.

### Creating a circuit

![anonymous_protocol_messages_3hops](https://cloud.githubusercontent.com/assets/325224/3162750/803ba3e2-eb38-11e3-9f4e-73963e49fe87.png)

The creation process is initiated by sending a CREATE message. There are
two distinct cases when a circuit is made. In the first case the originator initiates
the creation of the circuit. In the second case the end of the circuit creates a circuit
by request of the originator, extending the original circuit. It is important that the
recipient of the CREATE cannot distinguish between these two cases, otherwise
the identity of the originator can be trivially determined. When the originator wants to create a new circuit it sends a CREATE message to the first hop, containing the circuit id the originator assigned to this circuit. When the first hop accepts the CREATE request it sends a CREATED message back as
confirmation.

Message types:
*   CREATE Each time a node wants to create a new circuit it sends the CREATE message to the first hop.
*   CREATED When a node confirms a CREATE request it sends back a CREATED message.
*   EXTEND When a node wants to extend its circuit it sends an EXTEND message along the circuit.
*   EXTENDED If the circuit has been extended the EXTENDED message propagates back to the origin.
*   DATA Transferring data between nodes is done using the DATA packet. If a packet cannot be routed it will be sent over a direct line, the sending node acts as EXIT node.
*   PING Requests a PONG for keep-alive purposes, also used for circuit breakdown detection.
*   PONG Reply to incoming PING messages 


Show below is the onion encryption and decryption. We use a simple Socks5 interface to talk to the circuits. 
![anonymous_protocol_stack_socks5](https://cloud.githubusercontent.com/assets/325224/3162861/8c057b70-eb39-11e3-8eae-525c815453b3.png)

The detailed byte-accurate specification of our enhanced TOR-subset is as follows:
![anonymous_protocol_stack_byte_format](https://cloud.githubusercontent.com/assets/325224/3162903/05bb4800-eb3a-11e3-9f69-5e078c21c94a.png)

### Packet Encryption
Received packets are always partially encrypted. The packet header is unencrypted
and consist only of the circuit identifier. The packet content is always encrypted.
The way the recipient of a packet decrypts the packet content depends on what
the recipient knows about the circuit on which the packet was received. Public key
encryption is done using Elliptic Curve Elgamal encryption. Diffie Hellman data g
mod G and g mod G are calculated randomly per hop per circuit with g = 2 and
G = the 2048 bit prime defined in RFC3526[24]. AES encryption and decryption is
done with the first 128 bits of the SHA-1 hash of the shared DH secret.
There are five different ways to decrypt an incoming packet which depend on
the circuit identifier and position of the node in the circuit:

• Circuit identifier + sender combination unknown
The packet is decrypted with the private key of the recipient. Drop packet if
unencrypted packet is unreadable or not a CREATE packet.

• Circuit identifier + sender combination known, last node in circuit
The packet is decrypted with AES and the shared secret that the recipient
knows it has with the circuit identifier. Possible packet types: Data request or
EXTEND.

• Circuit identifier + sender combination known, first node in circuit
The packet is decrypted concurrently with AES and the shared secrets that the
recipient knows it has with each hop in the circuit, starting from the endpoint
to the first node in the circuit. Possible packet types: EXTENDED or RELAY.

• Circuit identifier + sender combination known, direction endpoint
The packet is decrypted with AES and the shared secret that the recipient
knows it has with the circuit identifier. Possible packet types: RELAY.

• Circuit identifier + sender combination known, direction originator
The packet is encrypted with AES and the shared secret that the recipient
knows it has with the circuit identifier. Possible packet types: RELAY.
The originator of the circuit is the only node in the circuit that initiates packet
transmission. The sent packets are always encrypted depending on the type of
packet and status of the circuit.

### Trials and production-level code
We try to remove bugs, issues and performance problems with our testing framework running on our university supercomputer cluster, several large-scale trials and simple unit tests.

Our first milestone was [5 MByte/sec download speeds](https://www.youtube.com/watch?v=FHXhIesPadQ) with simple unencrypted relays in November 2013.

Anonymous downloading of a Bittorrent swarm was tested during a successful [small trial](https://github.com/Tribler/tribler/issues/119) in December 2013. 
![December 2013 trial with TOR-like onion routing for anonymous swarm downloading](https://f.cloud.github.com/assets/1564257/1705374/ee2eb2ea-60dc-11e3-8977-181185416a63.png)

Stress testing using 8-hops (thus 8 layers of encryption) on 21 March 2014. We surprisingly even got 147 KByte/seconds with such a CPU-heavy test and few code optimizations.
![anonymous_protocol_stress_test_8hops](https://cloud.githubusercontent.com/assets/325224/3162970/d276c928-eb3a-11e3-96a2-60788fc910dd.png)

Tribler V6.3 release includes an anonymous test download via roughly 8 onion circuits of 3-hops each. A total of 50MByte is downloaded to test the encryption efficiency, download speed and robustness of our approach.

For the big release of Tribler V7.0 we will offer generic anonymous downloading and streaming of any content. Last February'14 we already got this operational in principle. However, more trials and testing is needed to ensure is will scale to potentially over a million of users. 
![tribler_6 3pre_anonymous_downloading_checkbox_27feb2-014](https://cloud.githubusercontent.com/assets/325224/3163061/a42043dc-eb3b-11e3-837b-22b632e68252.png)

We use [our Jenkin server](http://Jenkins.tribler.org) to conduct automatic testing.
The current code is able to obtain 5 MByte/sec throughput when all encryption is disabled. With encryption enabled on modest hardware this is reduced to .5 MByte/sec. A clear point for improvement.
![automatic code testing on the DAS4 computer cluster](http://jenkins.tribler.org/job/Experiment_AnonTunnel_gumby/206/label=das4_delft/artifact/output//speeds.png)
A new Beta feature is making the encryption-layer tolerant to [packet loss](http://jenkins.tribler.org/job/Experiment_AnonTunnel_Packetloss_gumby/). 

### Known weaknesses 

_We weaken security with decentralization._

We build upon the excellent work by the Tor community. Decentralization unfortunately makes our approach weaker then the original Tor protocol plus network. The Sybil attack is a known weakness in the current anonymous streaming design. We have [conducted years of research](https://www.google.com/search?q=sybil+attack+%2B%22pouwelse%22) on Sybil attack defenses. However, it will take a single developer over a whole year to implement these ideas. Volunteers welcome!

### ToDo list

1. For now we do not use padding on every message
1. For testing we still rely on easy ECB mode. This _really_ needs to move to something fancy and be resilient to packet loss. We have some initial opportunistic counter-mode plus session key implemented test code.
1. Incentive compatibility. Use our robust reputations to prevent freeriding
1. Sybil attack countermeasures
1. use DTLS for point-to-point link encryption