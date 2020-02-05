Here we will describe *Trustchain* architecture to support P2P applications that require auditing and accounting. 

## Design goals

- Simplicity 
- Lightweight 
- Scalability with throughput and participants 
- Work with Selfish participants 

## Design decisions 

- Casual event ordering 
- Ad-hoc collaboration 
- Lazy verification 
- Event-driven architecture 
- Security through random audits 
- Tamper-proof data structure through peers entanglement 
- No global consensus 
- Application-depended validation logic 

## TrustChain block format 

![TrustChain block structure](https://user-images.githubusercontent.com/1707075/73859374-37d17b80-483a-11ea-9751-bd94a69b10c3.png)

Network message: 
- Subject: Public key

## Entanglement 

## Databases
 - Block store: 
  + Append-only persistent storage 
  + Simple (key/value?) store 
  + Stores block in raw format(for network exchange) 
  + O(1) for fetching block and all related blocks (confirmations, linked blocks)
 
 - Index Store

## Use cases and applications 

1) **Bandwidth accounting**
 
Record pairwise exchanges of bandwidth. 
   + Exit node customer selection
      - Based on the relative ranking of the candidates
      - Address possible sybil attacks  
   + Freerider detection  ...

2) **Currency accounting** 
 
Record pairwise exchanges of bandwidth. 
   + Market 
   + Auctions 
   + Credit system 

3) **Identity**

Attributes and attestation accounting 

4) **Reputation Accounting**

 - Media market 

5) **Orders/ Interest recording ** 

 - Used in matchmaking 



  


 