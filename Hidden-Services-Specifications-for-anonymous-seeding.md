# Hidden Seeding Services Specifications
The design specification described is mostly based on the ideas and excellent work of the people behind the Tor Project. Tor Hidden services are the leading solution for anonymous webhosting, but unsuitable for video streaming - like YouTube, because it is too slow. Tor also depends on a number of `trusted' central directory servers. Our approach uses the UDP protocol and does not rely on central directory servers.

## Hidden services
Hidden services are services that receive all inbound connections via an onion routing circuit. They preserve full
anonymity because connections are encrypted from end to end, thus there are no exit nodes that may be subject of
being eavesdropped. Hidden services ensure that people who offer controversial video material are protected online. Their identity remains hidden.

## Relay cell types
To set up a hidden seeding service, tunnels from different entities have to be created in parallel with each other. 
![Hiddenservice](https://raw.githubusercontent.com/rjruigrok/uploads/master/tribler-cells/hiddenservice.png)

The following table explains which messages are transferred for setting up a connection between a seeder and leecher.  
<!---
|                        	| Step # 	| Seeder | Leecher  | DHT	| Introduction point(s)   	| Rendezvous Point   	| Rendezvous cookie        	|
|------------------------	|--------	|---------------------	|--------	|-------	|------	|------	|-------------	|
|        ESTABLISH_INTRO 	| 1      	| FROM                	|        	|       	| TO   	|      	|             	|
|      INTRO_ESTABLISHED 	| 1      	| TO                  	|        	|       	| FROM 	|      	|             	|
|  DHT_ANNOUNCE 	| 1      	| FROM                	|        	| TO    	|      	|      	|             	|
|              DHT_FETCH 	| 1      	|                     	| FETCH  	| FROM  	|      	|      	|             	|
|   ESTABLISH_RENDEZVOUS 	| 2      	|                     	| FROM   	|       	|      	| TO   	| created     	|
| RENDEZVOUS_ESTABLISHED 	| 2      	|                     	| TO     	|       	|      	| FROM 	| associated  	|
|             INTRODUCE1 	| 3      	|                     	| FROM   	|       	| TO   	|      	| transferred 	|
|             INTRODUCE2 	| 3      	| TO                  	|        	|       	| FROM  |      	| transferred 	|
|            RENDEZVOUS1 	| 4     	| FROM                	|        	|       	|      	| TO   	| checked     	|
|            RENDEZVOUS2 	| 4     	|                     	| TO     	|       	|      	| FROM 	|             	|
-->
![tablecells](https://raw.githubusercontent.com/rjruigrok/uploads/master/tribler-cells/table.png)

### Step 1: Setting up Hidden Service
* Bob sets up a number of anonymous tunnels, and assigns each of the exit nodes to be an introduction point by sending ```ESTABLISH_INTRO``` to them. 
![ESTABLISH_INTRO](https://raw.githubusercontent.com/rjruigrok/uploads/master/tribler-cells/1.png)
* Each of the introduction points checks after receiving ```ESTABLISH_INTRO``` for the signature whether the payload is valid. If this check succeeds, an ```INTRO_ESTABLISHED``` cell without payload is sent back to Bob. 
![INTRO_ESTABLISHED](https://raw.githubusercontent.com/rjruigrok/uploads/master/tribler-cells/2.png)
* Bob modifies a torrent file by adding an anonymous=1 flag to the info-section, and announces this new torrent into the DHT via libtorrent. 

### Step 2: Setting up the Rendezvous-Point
* Alice fetches information about the anonymous=1 torrent from the DHT, and receives the location of the introduction points. 
* Alice establishes a rendezvous circuit to a rendezvous point (RP). After building a circuit, an ```ESTABLISH_RENDEZVOUS``` message will be send to the exit node, with a random chosen single-use rendezvous-cookie as payload.
![ESTABLISH_RENDEZVOUS](https://raw.githubusercontent.com/rjruigrok/uploads/master/tribler-cells/3.png)
* After receiving the ```ESTABLISH_RENDEZVOUS```, the node is marked as a rendezvous point, it will associate the circuit it is connected to the received rendezvous-cookie. It will then reply with a ```RENDEZVOUS_ESTABLISHED``` message back to Alice.
![RENDEZVOUS_ESTABLISHED](https://raw.githubusercontent.com/rjruigrok/uploads/master/tribler-cells/4.png)

### Step 3: Introduce to Introduction Points
*  Alice builds a new circuit to one of the introduction points of Bob, and sends an ```INTRODUCE1``` message over this circuit. 
![INTRODUCE1](https://raw.githubusercontent.com/rjruigrok/uploads/master/tribler-cells/5.png)
* If the introduction point recognizes the service_key received by the ```INTRODUCE1```, the contents of ```INTRODUCE1``` are relayed down by a new message ```INTRODUCE2``` to Bob. 
![INTRODUCE2](https://raw.githubusercontent.com/rjruigrok/uploads/master/tribler-cells/6.png)

### Step 4: Rendezvous to Rendezvous Point
* Bob builds a new circuit ending at the rendezvous-point of Alice, and sends a ```RENDEZVOUS1``` message along the circuit. 
![RENDEZVOUS1](https://raw.githubusercontent.com/rjruigrok/uploads/master/tribler-cells/7.png)
* When the rendezvous point receives a ```RENDEZVOUS1``` message and the rendezvous-cookie is valid, it relays this cell as a ```RENDEZVOUS2``` message. 
![RENDEZVOUS2](https://raw.githubusercontent.com/rjruigrok/uploads/master/tribler-cells/8.png)
* When Alice receives a ```RENDEZVOUS2``` message, the handshake is completed. Alice initiates the downloading via a libtorrent session that gets its data over the circuit, which will be received by Bob. 


This circuit is end-to-end encrypted between Alice and Bob, making it impossible for outstanders to see what data is transferred over the circuit.

## Detailed technical design issues

### Circumventing central directory servers
In the original TOR design, central directory servers called HSDirs are used for retrieving information about a hidden service, like the service-key and public keys of the introduction points. In a peer-to-peer environment such a central server does not exist, as the system works as a fully decentralized network of Torrent peers. 

### Connectability problem
One of the biggest issues with hidden seeding services, is to work around the connectability problem. This problem is caused by the Internet users that are behind a firewall or NAT. These users are not by default connectible, some ports are closed, thus making it impossible to connect from an outbound address. Trying to set up a circuit where some candidates are not connectible make it hard (and sometimes impossible) to connect. If B is able to communicate to both A and C, it is not necessarily true that A and C can also communicate with each other, since C is behind a NAT and thus not connectible. 

### Circuit vulnerabilities
An introduction point is able to abuse various vulnerabilities, most of them should be eliminated in some way to guarantee a fully end-to-end encrypted anonymous connection. 
* **Introduction point in the middle attack** - When the introduction point is asked for keys, it can return a self-made forged key. The downloader uses this key to encode its messages containing the location of the rendezvous-point, rendezvous-cookie and first part of the Diffie-Hellman handshake. After reading (and possibly modifying!) the contents of the message, it encrypts the message with the key of the seeder, and relays the message to the seeder. Both the seeder and downloader are not able to detect this attack. 
* **Identical intruduction and rendezvous points attack** - When the downloader chooses a rendezvous-point that is the same as the chosen introduction-point from the seeder, this will yield strange results. This problem can be partially solved by applying an extra check that rendezvous-point and introduction-point may not be the same, but in the case where the introduction-point is a fraud, it may select a rendezvous-point itself, and intercept the second part of the Diffie-Hellman handshake. 
* **Spoofing circuits** - A first hop in the circuit can pretend extending a circuit, by generating random keys that point to himself or other forged nodes. The initiator can't detect such an attack, but all data can be eavesdropped as all forged hops can share the secrets with each other. 


### Implementation: first operational code

Can be found here: https://github.com/egbertbouman/tribler/tree/hidden_services

### ?
Leading libraries such Libtorrent support streaming and DHT announces. What IPv4 do we use for the Libtorrent.add-peer() call?
With a one-time key for each connection, how can we offer PEX-like functionality?
Can we use the DHT exclusively to discover all the seeders in a swarm? Will increase latency (200-400 ms) interfere with (e.g. slow down) the LEDBAT congestion control algorithm?

