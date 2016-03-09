# Multi-chain specifications

_work in progress_

### Multi-chain is an accounting system for community contributions. 

It is designed to be scalable from the start and incrementally improved over the coming years to be robust, attack-resilient, and accurate.
The log stores a block for each transaction. This block transcribes the amount of MB's that are up- and downloaded between two peers, identified by their public keys. The peers also keep track of their total up- and download MB's. To prevent the creation of false records, the block is signed by both parties. To prevent people from hiding some of their blocks, and thereby their history, the blocks are chained together to form a blockchain. This means that for each peer there exists a unique, ordered sequence of blocks. This order is indicated by a sequence number for each peer that is included in the block. To prevent peers from replacing blocks in the chain, each block contains a hash that refers to the previous block.

### The Multichain block

The block then consists of the following fields:

The transaction part, which both peers always have:
 - up
 - down
 - public key requester
 - public key responder

The requester part, that contains the multichain status of the requester, and its signature. This is intially only guaranteed to be known for the requester:
 - total up requester
 - total down requester
 - sequence number requester
 - previous hash requester (hashes all fields above it)
 - signature requester (signs all fields above it)

The responder part, same as above, but for the responder.
 - total up responder
 - total down responder
 - sequence number responder
 - previous hash responder (hashes all fields above it)
 - signature responder (signs all fields above it)

### Block request & response
When a peers wants to create a multichain block, he sends a request message to the peer it has interacted with. This request contains the transaction part and the requester part 
The signing of blocks occurs between to peers over the internet. This means it there can be a significant delay between the sending of a request and the receiving of a request. Because a peer should be able to interact with a large number of peers simultaneously, the chain should be able to be extended while waiting for a response. In order to do this the requester of a block should refer to the previous block using the hash of only his part. 