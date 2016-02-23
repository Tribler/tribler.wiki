# Multi-chain specifications

_work in progress_

Multi-chain is an accounting system for community contributions. 

It is designed to be scalable from the start and incrementally improved over the coming years to be robust, attack-resilient, and accurate.

## Append-only log with cryptographically signed transactions

Multi-chain is simply a log of transactions in a format that aims to resists tampering.

## Wire protocol specifications

| FIELDS                     	|                            	|                            	|
|----------------------------	|----------------------------	|----------------------------	|
| public key A               	| public key B               	| Sequence number A          	|
| Total counters A (up/down) 	| Transaction data (up/down) 	| Prior record hash A        	|
| Signature A                	| Sequence number B          	| Total counters B (up/down) 	|
| Prior record hash B        	| Signature B                	|                            	|