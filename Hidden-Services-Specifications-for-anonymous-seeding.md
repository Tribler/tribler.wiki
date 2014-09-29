# Hidden Services Specifications for anonymous seeding

Hidden services ensure that people which offer controversial video material are protected online. Their identity remains hidden. 

_Tor_ hidden services are the leading solution for anonymous webhosting, but unsuitable for Youtube-like video streaming. This specification is mostly based on the Tor approach, with enhancements to support HD-quality video streaming. For instance, use of the UDP protocol and relying on a DHT to decentralise central directory servers.

## Hidden services
Hidden services are services that receive all inbound connections via an onion routing circuit. They preserve full anonymity because connections are encrypted from end to end, thus there are no exit nodes that may be subject of being eavesdropped.

### Example set-up for a hidden seeding service
1. Bob sets up a number of anonymous tunnels, and assigns each of the exit nodes to be an introduction point by sending ```ESTABLISH_INTRO``` to them with payload:
  * Key length
  * Single-use service key
  * Hash of the session info
  * ... and a signature of previous 3 together
2. Each of the introduction points checks after receiving ```ESTABLISH_INTRO``` for the signature whether the payload is valid. If this check succeeds, an ```INTRO_ESTABLISHED``` cell without payload is sent back to Bob.
3. Bob modifies a torrent file by adding an anonymous=1 flag to the info-section, and announces this new torrent into the DHT via libtorrent. 
The descriptor contains: (TODO: rewrite)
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
4. (REWRITE) Upon receiving a service descriptor at HSDir, the timestamp and signature are checked to the enclosed public key. If this check succeeds, the directory server will remember this descriptor for a number of hours after the timestamp. Alice finds the anonymous torrent of Bob via an anonymous tunnel. Alice fetches this torrent.
5. Alice establishes a rendezvous circuit to a rendezvous point (RP). After building a circuit, an ```ESTABLISH_RENDEZVOUS``` message will be send to the exit node, with a random chosen single-use rendezvous-cookie as payload. 
6. After receiving the ```ESTABLISH_RENDEZVOUS```, a node is marked as rendezvous point, it will associate the circuit it is connected to the received rendezvous-cookie. It will then reply with a ```RENDEZVOUS_ESTABLISHED``` message back to Alice. 
7. Alice builds a new circuit to one of the introduction points of Bob, and sends an ```INTRODUCE1``` message over this circuit with payload: (TODO: REWRITE)
  * Info-hash
  * Address
  * Port
  * Identity id of the rendezvous point
  * Onion key and length
  * Rendezvous cookie
  * First part of Diffie-hellman data g^x. 
8. If the introduction point recognizes the info-hash received by the ```INTRODUCE1```, the contents of ```INTRODUCE1``` are relayed down by a new message ```INTRODUCE2``` to Bob. 
9. Bob will reply with an empty ```INTRODUCE_ACK``` message over this circuit. 
10. Bob builds a new circuit ending at the rendezvous-point of Alice, and sends a ```RENDEZVOUS1``` message along the circuit with payload: 
  * Rendezvous-cookie
  * Second part of Diffie-Hellman data g^x. 
  * Handshake-digest. 
11. When the rendezvous point receives a ```RENDEZVOUS1``` message and the rendezvouz-cookie is valid, it relays this cell as a ```RENDEZVOUS2``` message with payload: 
  * Second part of Diffie-Hellman data g^x
  * Handshake-digest. 
12. When Alice receives a ```RENDEZVOUS2``` message, the handshake is completed. Alice initiates leeching of data by sending a ??? request over the circuit, which will be received by Bob, which makes Bob the exit node for this connection.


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
