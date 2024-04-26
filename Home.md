# Tribler: an attack-resilient micro-economy for media

- Anonymous Tor-like downloads and fast search
- Earn _seeding_ tokens
- Reward content creators

![Tribler Search V7.0](https://forum.tribler.org/uploads/default/original/1X/5647cea951c888736c2f4c78e012096700805088.png)

Tribler is a Bittorrent-compatible alternative to Youtube.
It is designed to protect your privacy, build a web-of-trust, be attack-resilient, and
reward content creators directly.
We are building a micro-economy without banks, without advertisers,
and without any government.
Together [with Harvard University](http://news.harvard.edu/gazette/story/2007/08/creating-a-computer-currency/), the Tribler team deployed one of the first
fully distributed ledgers in August 2007, see [BBC News coverge](http://news.bbc.co.uk/2/hi/technology/6971904.stm) and a [New Scientist article](http://www.newscientist.com/article/dn12565-bandwidth-could-be-a-new-global-currency.html).
In coming years we will further expand our micro-economy based on _bandwidth tokens_.
We aim to become the key place where audiences find their torrents, creative talents
get discovered, and artists get financial rewards from their fans.
Tribler is the place where 100 percent of the money goes to artists and the people that run the infrastructure.

Our mission: _re-inventing media and money_.

Over 2 million people have used Tribler over the years.
The Tribler project was started in 2005 at Delft University of Technology
and over 100+ developers contributed code to it.
We are continuously improving it and further expanding the scientific developers team.

Technical foundations of Tribler are the Bittorrent protocol,
an overlay for P2P communication across NAT/firewalls, 
gradual building of trust in public keys with Bittorrent seeding,
and our token economy with incentives for Tor-like relaying and hidden seeding.
For 12 years we have been building a very robust self-organising Peer-to-Peer system. 
Today Tribler is robust: "the only way to take Tribler down is to take The Internet down" (but a single software bug could end everything).

## Current items under active development ##

This wiki page contains our main technical documentation, highlights:
- Trustchain: our 10.000 transactions per second ledger
- Token economy and decentral market

|               Topic and open Github issue                         |   Researcher  |
| ----------------------------------------------------------------- | ------------- |
| [On-device decentralised AI](https://github.com/Tribler/tribler/issues/7586) - phd level | Petru |
| [Trustworthy data for generative AI](https://github.com/Tribler/tribler/issues/7290) - phd level | Marcel |
| [5G overlay network for decentralised On-Device Machine Learning](https://github.com/Tribler/tribler/issues/7258) | Orestis Kanaris |
| [True decentralised on-device machine learning](https://github.com/Tribler/tribler/issues/7254) | Quinten |
| [exploring LLM as a database](https://github.com/Tribler/tribler/issues/7435) | Xueyuan Chen |
| [Offline digital Euro: a first design and implementation](https://github.com/Tribler/tribler/issues/7431) | Leon |
| [passport-grade digital identity with DDoS protection using IP reputation](https://github.com/Tribler/tribler/issues/7481) | Adrian |
| [Web3Recommend: Decentralised Web3 social recommendations with trust and relevance balance](https://github.com/Tribler/tribler/issues/6942) | [Rohan Madhwal](https://github.com/rmadhwal)
|Making Trustchain scale to enterprise level [with a large stress testing experiment](https://github.com/Tribler/tribler/issues/4140) |Bulat Nasrulin|
|IPv8 resilient overlay: [Sybil-resilience through latency-based shadow-banning](https://github.com/Tribler/tribler/issues/2541)|Quinten Stokkink|
|[Universal wallet](https://github.com/Tribler/tribler/issues/5576) for identity, attestations, and money|Rowdy Chotkan|
|[Gossiping torrent popularity to scale to millions of torrents](https://github.com/Tribler/tribler/issues/4256)|Sandip, Alexander and Andrei|

Open projects for new TUDelft master thesis students: Tor-like streaming, self-sovereign identity and authentication on Android, relevance ranking of search results (+swarm popularity), perfect metadata through distributed crowdsourcing, self-reinforcing trust, and perfect network connectivity using NAT/Firewall traversal.
Speculative projects with long-term focus: [prediction market for climate change](https://github.com/Tribler/tribler/issues/2882). A [market designed against](https://www.google.nl/search?q=anti+hft) frontrunners and high-frequency trading abusers in general.

|               Project: Waiting for new developers                |   Prior Dev   |
| ----------------------------------------------------------------- | ------------- |
|[Deceptively simple trust model](https://github.com/Tribler/tribler/issues/4481) |Alexander Stannat|
|Beyond decentral exchanges: [Single universal global market](https://github.com/Tribler/tribler/issues/5221) | Joost V.|
|[EuroToken - an open alternative to Facebook Libra](https://github.com/Tribler/tribler/issues/4629) and JPMorgan coin |Wessel Blokzijl|
|[ArtistCoin - Fairness for artists](https://github.com/Tribler/tribler/issues/5134), audio streaming service without any intermediaries | Tim W.|
|[Real-time updates to the trust model and visualisation](https://github.com/Tribler/tribler/issues/10) of random walks| Can Umut|
|Youtube-like scale: [Gigachannels with 1 billion magnet links](https://github.com/Tribler/tribler/issues/3971) |Vadim|
| A [live token economy](https://github.com/Tribler/tribler/issues/3337) and distributed [marketplace for bandwidth tokens](https://github.com/Tribler/tribler/issues/2559) |Martijn de Vos|
|Low-level debugging of [Tor-like tunnels](https://github.com/Tribler/tribler/issues/2620) and [performance in general](https://github.com/Tribler/tribler/issues/2548)|Vadim|
|[Blockchain: detect freeriders, refuse service](https://github.com/Tribler/tribler/issues/2571); anon compatible|Ewout Bongers|
|self-sovereign identity+trust: [overview](https://github.com/Tribler/tribler/issues/2682), [biometric validation](https://github.com/Tribler/tribler/issues/2812), boosted [privacy](https://github.com/Tribler/tribler/issues/3013), and [voting pass](https://github.com/Tribler/tribler/issues/2918) |8 students|
|Distributed Apps: [autonomous code execution using IPv8 plugins](https://github.com/Tribler/tribler/issues/2943) |Mitchell Olsthoorn|
| P2P 4G - [Universal connectivity using imperfect hardware](https://github.com/Tribler/tribler/issues/4827) | Matt S. |
| Financial Engineering: [decentralised non-profit payment services](https://github.com/Tribler/tribler/issues/4044) |Jetse Brouwer|
|Walker infrastructure with [48 NAT boxes and automated NAT puncturing](https://github.com/Tribler/tribler/issues/2754) |Remko Naber|
|[Autonomous self-replicating code](https://github.com/Tribler/tribler/issues/2925) buy servers with Bitcoins |4 students|
| Prototype projects "Blockchain Engineering" Master course around [threshold encryption, trustchain, self-sovereign ID, etc](https://github.com/Tribler/tribler/issues?q=is%3Aissue++label%3A%22MSc+course+work%22) |45 master students|
|[Bottom-up consensus model with full scalability](https://github.com/Tribler/tribler/issues/2457) using checkpointing |Kelong Cong|
|PageRank-like trust model with [Sybil-attack resilience](https://github.com/Tribler/tribler/issues/1844)| Pim Otte |
|[Towards global consensus on trust](https://github.com/Tribler/tribler/issues/3357) within the Tribler micro-economy | Jan-Gerrit Harms |
|Decentral market primitives: [market order and execution engine fairness](https://github.com/Tribler/tribler/issues/3486) | Marc Juchli  |
|Decentral market: [privacy for traders and spam-resilience](https://github.com/Tribler/tribler/issues/2887) |Bas van Ijzendoorn|
|[Secure hardware storage](https://github.com/Tribler/tribler/issues/3064) of keys using PUF hardware| Ade Ade Setyawan Sajim |
|Blockchain: [self-reinforcing trust](https://github.com/Tribler/tribler/issues/2533) with collection of credit records | Pim Veldhuisen |
|[Fast anonymous streaming](https://github.com/Tribler/tribler/issues/1882) with Tor-like onion routing| Quinten Stokkink |
|[Attack-resilient social media](https://github.com/Tribler/tribler/issues/2231) on mobile devices, using LibTribler|Paul Brussee|
|Blockchain walker with attack-resilience and integrated NAT puncturing, [trusted peer discovery](https://github.com/Tribler/tribler/issues/2623) |Changliang|
|Blockchain: [earn credits with seeding](https://github.com/Tribler/tribler/issues/1842) on Kodi-like devices| Bohao Zhang |
|[crowdsourcing of rich metadata](https://github.com/Tribler/tribler/issues/2455) | Stijn van Schooten |
|Determine popularity+age of content with spam and attack resilience, [swarm size community](https://github.com/Tribler/tribler/issues/2783) | Chengxin Ma |
|[Adversarial search](https://github.com/Tribler/tribler/issues/2547): blockchain-based spam resilience in Youtube-like systems|Jelle Licht|
|Scalability: [donating TeraBytes](https://github.com/Tribler/tribler/issues/21) to crowdsourcing projects| Wouter Smit |
|Connecting banks to decentral markets through PSD2 open APIs |Kypianou|
|Crowdsourcing and investments|Bart Gout|
|re-use our decentral market platform for real-world business case, [crowdsourcing real-estate](https://github.com/Tribler/tribler/issues/2606) | 4 bsc students |
| Establish + Real-time display of [Blockchain trust](https://github.com/Tribler/tribler/issues/2905) | 20 Context project students |

## Aim: solving trust

Social media today is obsessed with profit, filled with advertisements,
overflowing with falsehoods, and infested with fake news.
We're trying to fix these hard problems in a unique way: by building trust.
Our audacious ambition is a clean-slate re-creation of The Internet itself with
foundations of trust.
Craiglist and eBay showed us in 1995 that trustworthy trade was possible online.
Uber, Etsy, and AirBnB show that entire industries can be disrupted by
a single platform with a natural monopoly.

For the past 18 years we have build and deployed platforms to create trust.
Before Wikipedia and Youtube existed we studied the mechanisms behind trust and user-generated content on a small scale.
Several years before Wikipedia emerged we [deployed a music encyclopedia with unconstrained write access](https://static.usenix.org/events/usenix2000/freenix/full_papers/pouwelse/pouwelse.pdf), it never became popular because we focused too much on software, instead community growth.

Today we keep a narrow focus and continuously expand Tribler with trustworthy
decentralized technology. We launched sub-second keyword search for
Bittorrent swarms without any server back in 2010 (see [our old Google Tech Talk](https://www.youtube.com/watch?v=ZXWMhreGiAU) on this topic). One of our operational trust browsing prototypes:
![trust browser](https://user-images.githubusercontent.com/15870543/27395330-b5621bce-56af-11e7-9ee8-60edb4b0e091.png)

Further reading:
- Our work from 2004, [2-year in-depth measurement and analysis of Bittorrent (.pdf 25 pages)](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.76.3107&rep=rep1&type=pdf), largest measurement to date.  Covers eight months of the BitTorrent/Suprnova.org file sharing ecosystem. In particular, we show measurement results of the popularity and the availability of BitTorrent, of its download performance, of the content lifetime, and of the structure of the community responsible for verifying uploaded content. 



## Tribler features and innovations

Tribler supports torrent search without websites, anonymous downloading, torrent streaming, channels of torrents, and sharing content for tokens. [Overview of Tribler (.html 5 pages)](http://sigmm.org/records/records1201/featured03.html).
All Tribler features are implemented in a completely distributed manner, not relying on any centralized component. 
Still, Tribler manages to remain fully backwards compatible with BitTorrent. [The 2006 overview of Tribler (.pdf 6 pages)](http://iptps06.cs.ucsb.edu/papers/Pouw-Tribler06.pdf) featuring taste groups, friends, friends-of-friends and faster downloads by donating bandwidth to friends ([protocol spec](http://svn.tribler.org/bt2-design/coop-download/trunk/note.tex) of friend boosting). 
Note that [the 2006-2009 Tribler protocol specification (.pdf 47 pages)](http://svn.tribler.org/bt2-design/proto-spec-unified/trunk/proto-spec-current.pdf) is now mostly outdated, as we switched to our new synchronization protocol called Dispersy (see below).

Trust in social media content is essential for a sustainable ecosystem.
We introduced channels of Bittorrent swarms [in 2009](https://www.tribler.org/LivePlaylists/) with the Tribler 4.x release.
Each user can vote on channels to increase their visibility and tell everybody the
channel owner is not a spammer and not spreading fake items.
The reputation of both the voters and channel owner are important.

Tribler protects your privacy by not storing anything on any server.
To protect your privacy even more, we have prototyped search algorithms
based on homomorphic cryptography.
We presented a [new algorithm system for privacy-respecting
scalable Gnutella-like search](https://github.com/Tribler/tribler/files/1649968/privacy_overlay.pdf) in 2014. 
Our approach to scalability is a similarity function in the encrypted domain (homomorphic), enabling semantic clustering with privacy.

Back in 2006 we introduced long-lived identities to separate trustworthy peers from
freeriders and spammers ([PermID](https://www.tribler.org/PermID/)). To protect your
privacy further we also devised an alternative to onion routing which potentially
could have stronger security guarantees (correlation attack).
See the details in this thesis on
[Multi-core architecture for anonymous Internet streaming](https://repository.tudelft.nl/islandora/object/uuid%3A3c7f869c-44b9-41f7-8deb-36ba284606cd)
which includes a performance analysis of running code.

Further reading for developers:
- [Running Tribler from sources in Eclipse](https://github.com/Tribler/tribler/wiki/Compiling-Tribler-from-sources-under-Eclipse)
- [Jenkins server for continuous integration, unit tests, installer builders and performance testing](http://jenkins.tribler.org/). You will find a lot of automatic running scripts there for things like correctness, NAT puncture performance and GUI tests.
- [Tribler development pointers / starting point for new developers](https://github.com/Tribler/tribler/wiki/Tribler-Development-Pointers)
- [Python source code doc directory](https://github.com/Tribler/tribler/tree/devel/doc)
- [Tribler can run as a background process with this API](https://github.com/Tribler/tribler/blob/devel/doc/restapi/introduction.rst)


## Our primitive 2007 distributed ledger and Trustchain (2012)


We deployed one of the worlds first fully distributed ledgers in August of [2007](http://news.bbc.co.uk/2/hi/technology/6971904.stm). 
For over a decade we meticulously measured, analysed, improved, and enhanced this live system. 
Today it defines the state-of-the-art in blockchain research, but in the early days it barely functioned at all.
A total of five Ph.D. students of Delft contributed key parts and upgrades.

At launch we called our initiative "_bandwidth-as-a-currency_". Today we have specific terminology for what we did: a token economy.
We are making Internet bandwidth a tradable commodity without any middleman or need for any centralised governance. 
Our efforts span over a decade, making us the veterans in the field.
Our ledger provides an incentive for Bittorrent seeding and Tor-like relaying.
For numerous years the tit-for-tat algorithm provided the only incentive for contributions in Bittorrent.
No incentive for seeding existed, except when central servers kept track of your uploads and downloads.
We measured closed invite-only communities for numerous years and mathematically showed their rich-get-richer properties. For details see [Fast download but eternal seeding: the reward and punishment of sharing ratio enforcement](http://publicatio.bibl.u-szeged.hu/2509/1/SRE-p2p11-final-version.pdf) and our measurement paper [understanding bandwidth economics and ratio enforcement (.pdf 5 pages)](http://www.usenix.org/event/iptps10/tech/full_papers/Meulpolder.pdf). 
We measured 508,269 peers in 444 swarms within five BitTorrent communities, ranging from public to highly elite. We observe download performance, connectability, seeder/leecher ratios, seeding duration, and statistics regarding the resource supply.

We got inspiration for a novel blockchain design based on operating our own ledger and studying token economies.
Our current work is called Trustchain, a unique design from 2012 where all participants have their own personal blockchain and create their own genesis block.
Our older work used a graph-based approach and graph-based reputation algorithms.
Trustchain records transactions in a tamper-proof and scalable manner. 
It does not require mining and does not try to solve the double spending problem. 
Our primitive 2007 ledger pre-dates Bitcoin, additionally our 2012 DAG-based approach pre-dates IOTA and the Texas DAG patents.

We are fans of Bitcoin, but also showed in [an early analysis](https://web.archive.org/web/20141218123940/http://www.pds.ewi.tudelft.nl/~victor/bitcoin.html) the flaws in this concept.
Our approach to digital signatures is the essential difference which sets us apart from others.
Mono-signatures form the foundation of all other projects we have seen in the past decade.
Meaning, in systems such as Bitcoin a transaction is already valid with a single signature.
Our Trustchain design does not permit transactions with merely a single signature.
Trustchain only supports multi-party agreement recording, others are not valid.
We believe that we created a more powerful system by removing single-signature transactions. 
Only time can tell the usefullness of this academically-pure and minimal design.

The foundation of our approach is making repeated successful interactions between actors explicit and durable. 
Cryptographically signed records of successful encounters serve as proof-of-work certificates. 
The validity and value of these certificates is determined by a trust and reputation system.
Relaying for anonymity and seeding in Tribler constitutes work which is rewarded with a signed certificate.
Helping others and uploading in Bittorrent swarms is rewarded with bandwidth tokens (e.g. signed certificates).
Mining in our system becomes download parts of a swarm and uploading them to multiple interested parties.
In 2013 we got the credit mining part of our system operational in early Beta.
The screenshot below from November 2013 shows the boosting of various swarms.
Note the investment yields of "struck gold" and "poor" in the right column.

![Screenshot of our credit mining Beta code from November 2013, showing the boosting of various swarms](https://cloud.githubusercontent.com/assets/325224/2731498/e3ac1522-c62d-11e3-9711-dd2ba72652d0.png)


Further reading:
- [2024 decentralised AI demo](https://huggingface.co/spaces/tribler/de-dsi), critically relies on a trust framework
- [Trustchain IETF Draft Internet Standards proposal](https://tools.ietf.org/html/draft-pouwelse-trustchain-00)
- [Scientific 2010 publication on BarterCast ledger (.pdf 8 pages)](http://www.asci.tudelft.nl/media/proceedings_asci_conference_2010/asci2010_submission_14.pdf). 
- Our [original BarterCast protocol](http://www.pds.ewi.tudelft.nl/~epema/Papers/2009/HotP2P2009.pdf) publication 2009.
- The [DropEdge enhancement was proposed to BarterCast together with Harvard and Berkeley scientists (.pdf 42 pages)](http://www.ifi.uzh.ch/ce/publications/Accounting_Mechanisms.pdf) which makes the ledger harder to attack. 
- [Reducing the storage cost of our ledger and reputation system](https://link.springer.com/content/pdf/10.1007/978-3-642-30054-7_19.pdf) form 2012. 
- Key Internet deployment evaluation: [A Network Science Perspective of a Distributed Reputation Mechanism (.pdf 9 pages)](https://ieeexplore.ieee.org/document/6663517), from 2013.


## Our methodology: keep focus and dream big


For our narrow focus of a Bittorrent client we are exploring the fundamentals of
identity, trust, and trade. With over 1 billion users of Youtube and Bittorrent we know there
is a mass audience ready for something better.

Our approach has very boring foundations, when compared to newer and more sexy work, like IPFS, FileCoin, or Storj.
We first measured Bittorrent in 2002, it is a flourishing mature ecosystem and ready for an upgrade.
Bootstrapping an ecosystem is hard, we designed and deployed a superior alternative to Bittorrent.
It became an official [IETF Internet Standard](https://datatracker.ietf.org/doc/rfc7574/), but completely flopped.
This formed our preference for simplicity, elegance and our allergy for bloatware, clean-slate work, and over-engineering.
Numerous other projects try to create a generic approach using an ICO for funding and
promising the early adopters a dazzling return-on-investment.
Tribler is different. _rant warning_. We are non-profit academics. 
We do not want to replace the old elite with a new crypto-currency elite.
What is changed if we replace backroom deals, lobbyists, middleman, and legal monopolies with the tools of the new elite: 
algorithms, early investor rewards, proof-of-dominating-stake, and smart contracts? 
Replacing the analog world and breading digital-native inequality does not make the world a better place.
We are creating a micro-economy based on fairness, trust, equality, and self-governance.
By design we banish rent-seeking. Critical infrastructure rarely makes profit. We are trying to build critical infrastructure.


## Tor-inspired onion routing

As of December 2014 Tribler has a build-in version of a Tor-like anonymity system. This is completely disconnected from 'The' Tor network. It is still ongoing work. It gives you probably superior protection than a VPN, but no protection against resourceful spying agencies.

We have implemented the [main parts of the Tor wire protocol within Tribler](https://github.com/Tribler/tribler/blob/v6.3.1/Tribler/community/tunnel/community.py#L271). 
Instead of the TCP protocol that 'the' Tor network uses, we use UDP. 
The enables us to do NAT puncturing and traversal. 
We have created our own network using this Tor variant, our code is not compatible with normal Tor. 
Work started as a [small trial](https://github.com/Tribler/tribler/issues/119) in December 2013 with anonymous Bittorrent downloading. 
Essential part of our work is that everybody who downloads anonymously also becomes a relay. 
This brings the Bittorrent tit-for-tat idea to darknets. 
With this ongoing work we aim to offer in 2018 with Tribler V7.0 proxied downloading for any Bittorrent swarm.

![December 2013 trial with TOR-like onion routing for anonymous swarm downloading](https://f.cloud.github.com/assets/1564257/1705374/ee2eb2ea-60dc-11e3-8977-181185416a63.png)

Lengthy documentation in the form of two master thesis documents is available. First is a general documentation of the tunnel and relay mechanism, [Anonymous HD video streaming, .pdf 68 pages](http://repository.tudelft.nl/islandora/object/uuid%3A997890d1-4141-4597-92eb-3dbaa4dc44a1?collection=education). 
Second is focused on encryption part, called [Anonymous Internet: Anonymizing peer-to-peer traffic using applied cryptography, .pdf 85 pages](http://repository.tudelft.nl/islandora/object/uuid%3Ace3bd867-6540-426d-87d0-348bdf78279d?collection=education). 
In addition, there are the specifications for the protocols
for [anonymous downloading](https://github.com/Tribler/tribler/wiki/Anonymous-Downloading-and-Streaming-specifications) and [hidden seeding](https://github.com/Tribler/tribler/wiki/Hidden-Services-Specifications-for-anonymous-seeding) on this wiki.


## overlay protocol for synchronization

The current foundation of Tribler is the Dispersy overlay. Dispersy functionality includes: making connections, sending messages, puncturing NAT boxes, and distributed database synchronization. Every 5 seconds Dispersy sends out a message to establish a new connection or re-connect to a known peer.
Note that [we are transitioning to a new overlay](https://github.com/qstokkink/py-ipv8) for the durations of 2018.

Overlay communication, peer discovery and content discovery (keyword search) are essential building blocks of a peer-to-peer system. Tribler preserves the content and peers it discovered in the past. Every Tribler client runs a full SQL database engine. Several times per second each Tribler peer sends and receives updates for this database. Our protocol for distributed database synchronization is called Dispersy. 
See a simple messaging client written with just a few lines of code as [a simple tutorial example](https://github.com/jarradh/DispersyExample); [outdated broken tutorial](https://github.com/Tribler/dispersy/blob/devel/doc/tutorial-part1.org).

The detailed wire protocol specification:
[introduction-request-1](https://github.com/Tribler/dispersy/blob/devel/docs/wire_protocol.rst#dispersy-introduction-request)

[Dispersy is a fully decentralized system for synchronization (.pdf)](https://d2k0ddhflgrk1i.cloudfront.net/EWI/Over%20de%20faculteit/Afdelingen/Software%20Technology/Distributed%20Systems/Technical%20Reports/2013/PDS-2013-002.pdf), capable of running in challenged network environments. Key features of Dispersy are stateless synchronization using Bloomfilters, decentralized NAT traversal, and data bundle selection algorithms that allow the system to scale over 100,000 bundles in the presence of high churn and high-load scenario's.

Dispersy uses a simple database schema, with the _sync_ table containing the data bundles to synchronise across peers in the _packet_ field.
![dispersy1](https://cloud.githubusercontent.com/assets/325224/3511069/a4b9d182-06ac-11e4-827b-69c71374492a.png)

## Android port of LibTribler

Android porting teams are working on the [downloading and Tor-like protocol part](https://github.com/rjagerman/AT3) of Tribler and the [overlay, channels and search](https://github.com/wtud/tsap) portions. As of June 2014 there is initial running code. The focus is on stability and creating a mature build environment using Jenkins. See below two actual screenshot of current running code. Download the alpha  .APK here: https://jenkins.tribler.org/job/Build-Tribler_Android-Python/lastBuild/

![LibTribler running as an CML-RPC service on Android](https://raw.githubusercontent.com/wtud/tsap/39add25ce1533be02cf5e544f096d15ee71e0c30/screenshots/home_screen_portrait_readme.png)

![TOR-like tunnels on Android with Bittorrent downloading](https://camo.githubusercontent.com/a18b5cd459e4ba97f4bc3b55e7e92b31d4b20ce7/687474703a2f2f666f72756d2e747269626c65722e6f72672f646f776e6c6f61642f66696c652e7068703f69643d323033)

## Stealth app for Android

The following work is ongoing. We have an [operational Android app](https://github.com/AlexKolpa/AndroidStealth/issues?state=open) that can spread itself via NFC. The app can spread viral via friends, even if it is blocked from a central app store.

Original student assignment: _The aim is to create an Open Source Android smartphone app to help bypass restrictions by non-democratic governments.  The Arab Spring showed the importance of video recording of mass protests. However, possession of a video recording on your phone of human rights violations and mass uprisings brings grave danger. The idea is to make this app “check-point-proof”, meaning that a somewhat knowledgeable person will not detect the presence of the app and will not discover any video content. The app itself should be hidden, you can make a “stealth” app by somehow removing the app icon from your app list (sadly it simply still shows up in the uninstall app list). The app is activated simply by “dialing” a secret telephone number or other method your deem secure. Starting point for your work can be found here: http://stackoverflow.com/questions/5921071/how-to-create-a-stealth-like-android-app.
Your Stealth app need to be able to virally spread and be able to bypass an government restrictions on the official app store. Include the feature for NFC and direct-wifi transfer of the .apk with an easy on-screen manual and steps. Thus users can pass your app along to their friends._

## NAT Traversal: 80% success rate

Peer-to-Peer (P2P) networks work on the presumption that all nodes in the network are connectable. However, NAT boxes and firewalls prevent connections to many nodes on the Internet. 
We created a method to puncture NATs which does not require a server. Our method is therefore a simple no-server-needed alternative to the complex STUN, TURN and [ICE](http://tools.ietf.org/html/rfc5245) approaches.
[We conducted one of the largest measurements of NAT/Firewall behavior and puncture efficiency in the wild](https://dl.ifip.org/db/conf/networking/networking2011-2/HalkesP11.pdf). Our method is a UDP hole-punching technique. We measured the success rate using volunteers running Tribler. Number of users in our trials are 907 and 1531 people. Our results show that UDP hole punching is an effective method to increase the connectability of peers on the Internet: approximately 64% of all peers are behind a NAT box or firewall. More than 80% of hole punching attempts between these peers succeed.

[Brief description of our UDP puncture method in IETF draft](http://tools.ietf.org/html/draft-ietf-ppsp-peer-protocol-03#section-3.10.2)

[Lengthy thesis work on UDP puncturing from 2005](http://kayapo.tribler.org/trac/raw-attachment/wiki/NATtraversal/remko_1035363_Onderzoekstaak_-_Final_Version.pdf)



## Roadmap 2030: a proven alternative model for capitalism

As Tribler scientists and engineer we are actively trying to make a better world.
Our micro-economy is our living lab for experimenting with alternative models for capitalism.
We aim to re-invent money by creating the first sustainable economy without
any moral hazards from bankers, politicians, and megacorporation.
Citizens and only the citizens are in control with self-governance.

**[Our grand vision in a 1+ hour lecture given at Stanford University, via their Youtube channel](http://www.youtube.com/watch?v=JQiLaKdzD0E)**. 
We want to do more then be a Youtube alternative. 
Our grand vision is liberating both media and money. 
See the talk [Abstract](http://www.stanford.edu/class/ee380/Abstracts/120530.html) and [slides (.pdf 78 pages)](http://www.tribler.org/trac/raw-attachment/wiki/P2P-Collective/EE380_Tribler_talk_Stanford__Pouwelse_Delft_University.pdf). Keywords: transform money, “Bank-of-Bits”, global financial meltdown isolation. Use cooperation&stability, not volatility&greed. 
Alter the essence of capitalism (rich get richer) by abolishing compound interest rate and facilitation of safe zero-cost money transfers & lending. 
We aim for a direct assault on the essence of capitalism, aiming even further then the Bitcoin accomplishment (bypassing the central bank).

Further reading:
- Our writup on InternetSociety.org on [liberating the media and Internet itself](http://www.internetsociety.org/articles/moving-toward-censorship-free-internet). 
- The challenge is to design a micro-economy where the attacker might even control the underlying infrastructure. [Our 2012 annoucement of our new focus on attack-resilience](http://torrentfreak.com/researchers-anonymous-bittorrent-client-120601/) was covered by numerous news organisations. [Fox News](http://www.foxnews.com/tech/2012/02/10/forget-megaupload-researchers-call-new-file-sharing-network-invincible/) and Russian Today called us the [the new weapon in the battle for Internet liberty](http://rt.com/usa/internet-war-new-tribler-941/).


## Tribler history

* 2019: Release of Gigachannels and Python3 compatibility
* 2018: Release of Tribler 7
* 2017: Release of IPv8 digital identity framework, successor of Dispersy
* 2017: First live tests with decentral marketplace 
* 2016: New blockchain deployment testing
* 2014: Test network goes live for anonymous Tor-like downloading (not connected in any with with 'the' Tor project)
* 2013: Anonymous Tor-like download trial
* 2012: Tribler Mobile live streaming from a phone camera
* 2011: Libswift accepted as an upcoming IETF Internet Standard
* 2010: Release of Dispersy network overlay framework
* 2010: [Splash](https://repository.tudelft.nl/islandora/object/uuid:52b586ea-6144-4b4e-a5a1-b05255ce493a/datastream/OBJ) framework for data synchronization tested
* 2010: Wikipedia.org uses our technology for live trial
* 2009: Large HD streaming trial with BBC
* 2008: Social network without servers and "easy" invites
* 2007: Our distributed ledger launched in the wild
* 2006: Tribler 1st release
* 2005: First Tribler code = social Bittorrent
* 2004: Slashdot for first time with largest Bittorrent study
