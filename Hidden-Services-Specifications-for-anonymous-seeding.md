# Hidden Services Specifications for anonymous seeding

Hidden services ensure that people which offer controversial video material are protected online. Their identity remains hidden. 

_Tor_ hidden services are the leading solution for anonymous webhosting, but unsuitable for Youtube-like video streaming. This specification is mostly based on the Tor approach, with enhancements to support HD-quality video streaming. For instance, use of the UDP protocol and relying on a DHT to decentralise central directory servers.

## Hidden services
Hidden services are services that receive all inbound connections via an onion routing circuit. They preserve full anonymity because connections are encrypted from end to end, thus there are no exit nodes that may be subject of being eavesdropped.

### Example set-up for a hidden seeding service
1. Bob configures his local onion proxy A, by specifying one or more virtual ports per service. Bob's onion proxy A establishes his introduction points by sending ```ESTABLISH_INTRO``` to a small number of onion routers, with payload:
  * Key length
  * Single-use service key
  * Hash of the session info
  * ... and a signature of previous 3 together
2. Each onion router in B checks after receiving ```ESTABLISH_INTRO``` for the signature whether the payload is valid, if the check succeeds, an ```INTRO_ESTABLISHED``` cell without payload is sent back to A.
3. Bob's onion proxy generates and advertises his descriptors to a changing subset of hidden service directories. The descriptor contains:
  * Rendezvous service descriptor, which changes from time to time
  * Version of the descriptor format
  * Permanent key, to verify the descriptor and signature
  * Secret id part, to verify the signed descriptor belongs to descriptor-id
  * Publication time of the service descriptor
  * Allowed protocol versions for introduction points
  * Encrypted list of introduction points,consisting of:
    * Introdunction point hashed identity key
    * IP address
    * Onion port
    * Onion key
    * Service key
    * Intro authentication
    * Signature of all above fields signed with private key of the hidden service
4. Upon receiving a service descriptor at HSDir, the timestamp and signature are checked to the enclosed public key. If this check succeeds, the directory server will remember this descriptor for a number of hours after the timestamp. Alice receives (somehow) a pointer (descriptor-id) to the hidden service of Bob. The onion proxy of Alice fetches the most recent service descriptor for this hidden service by asking it from a directory server with the descriptor id.
5. The onion proxy of Alice establishes a rendezvous circuit to a rendezvous point (RP). To build this circuit, an ```ESTABLISH_RENDEZVOUS``` message will be send to an arbitrary onion router, with a random chosen single-use rendezvous-cookie as payload. 
6. After receiving the ```ESTABLISH_RENDEZVOUS``` by the rendezvous point, it will associate the circuit to the received rendezvous-cookie. It will then reply with a ```RENDEZVOUS_ESTABLISHED``` message. 
7. Alice builds a circuit to one of the introduction points of Bob, and sends an ```INTRODUCE1``` message with payload: 
  * Hidden service key
  * Address
  * Port
  * Identity id of the rendezvous point
  * Onion key and length
  * Rendezvous cookie
  * Diffie-hellman data g^x. 
8. If the introduction point recognizes the service key received by the ```INTRODUCE1```, the contents of ```INTRODUCE1``` are relayed down by a new message ```INTRODUCE2``` to Bob. 
9. Bob’s onion proxy will reply with an empty ```INTRODUCE_ACK``` message. 
10. Bob’s onion proxy builds a new circuit ending at the rendezvouspoint of Alice, and sends a ```RENDEZVOUS1``` message along the circuit with payload: rendezvous-cookie, Diffie-Hellman, handshake-digest. 
11. When the rendezvous point receives a ```RENDEZVOUS1``` message and the rendevouz-cookie is valid, it relays this cell as a ```RENDEZVOUS2``` message, with payload: Diffie-Hellman, handshake-digest. 
12. When the onion proxy of Alice receives a ```RENDEZVOUS2``` message, the handshake is completed. Alice initiates streaming of data by sending a BEGIN message over the circuit, which will be received by the onion proxy of Bob, which makes Bob the exit node for this connection.


## Relay cell types
To set up a hidden seeding service, tunnels from different entities have to be created in parallel with each other. The following table explains which messages are transferred for setting up a connection between a seeder and leecher.  

|                        	| Step # 	| Hidden seeder | Hidden leecher  | DHT	| Introduction point(s)   	| Rendezvous Point   	| Rendezvous-cookie        	|
|------------------------	|--------	|---------------------	|--------	|-------	|------	|------	|-------------	|
|        ESTABLISH_INTRO 	| 1      	| FROM                	|        	|       	| TO   	|      	|             	|
|      INTRO_ESTABLISHED 	| 1      	| TO                  	|        	|       	| FROM 	|      	|             	|
|  DHT_ANNOUNCE 	| 1      	| FROM                	|        	| TO    	|      	|      	|             	|
|              DHT_FETCH 	| 1      	|                     	| FETCH  	| FROM  	|      	|      	|             	|
|   ESTABLISH_RENDEZVOUS 	| 2      	|                     	| FROM   	|       	|      	| TO   	| created     	|
| RENDEZVOUS_ESTABLISHED 	| 2      	|                     	| TO     	|       	|      	| FROM 	| associated  	|
|             INTRODUCE1 	| 3      	|                     	| FROM   	|       	| TO   	|      	| transferred 	|
|             INTRODUCE2 	| 3      	| TO                  	|        	|       	| FROM  |      	| transferred 	|
|          INTRODUCE_ACK 	| 3      	|                     	| TO     	|       	| FROM 	|      	|             	|
|            RENDEZVOUS1 	| 4     	| FROM                	|        	|       	|      	| TO   	| checked     	|
|            RENDEZVOUS2 	| 4     	|                     	| TO     	|       	|      	| FROM 	|             	|

![hidden_seeding](https://cloud.githubusercontent.com/assets/325224/4441011/d8f6a13a-47cc-11e4-916b-77d76824d0bc.jpg)


## Correlation attacks

## Detailed technical design issues

Leading libraries such Libtorrent support streaming and DHT announces. What IPv4 do we use for the Libtorrent.add-peer() call?
With a one-time key for each connection, how can we offer PEX-like functionality?
Can we use the DHT exclusively to discover all the seeders in a swarm? Will increase latency (200-400 ms) interfere with (e.g. slow down) the LEDBAT congestion control algorithm?
