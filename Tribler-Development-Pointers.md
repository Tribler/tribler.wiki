This page will contain an informal description of implemented Tribler concepts. It can be used as a starting point for new Tribler developers. This page will be extended and improved all the time.

* [Communities](#communities) 
* [Statistics](#statistics)

# Communities<a name="communities"></a>
A Tribler community is similar to a network overlay: users can generate/join/leave a community and exchange messages over it. For each community, the type of messages that can be sent over it can be defined. Tribler offers several predefined communities and allows developers to define/build their own communities. Note that some of these may be under construction, deprecated or broken.

## Available Communities
**AllChannel**: Auto-joined by all Tribler users. Used to spread (partial) torrent files to users so that search can indeed be decentralized. Note that these partial torrent files do not contain all file and tracker information.

**Bartercast3**: Deprecated.

**Bartercast4**: Auto-joined by all Tribler users. Used to retrieve interaction statistics.

**Channel**: TODO

**Demers**: Used within the Demers experiment only.

**Metadata**: TODO

**Search**: TODO

**Template**: Template community files.

**Tunnel**: Auto-joined by all Tribler users. Used to send and retrieve files anonymously using a Tor-like protocol (see [Hidden Services Specifications](https://github.com/Tribler/tribler/wiki/Hidden-Services-Specifications-for-anonymous-seeding)). 

## Generating a master member key
Every community has a unique master member key (i.e. it's community ID). You can generate it by running createkey.py in the tool folder of the dispersy repository (note: set PYTHONPATH to %WORKSPACE%/tribler/Tribler):

    ./tool/createkey.py high

Createkey can create keys of various strength, run ```./tool/createkey.py -h``` to see all.

# Statistics<a name="statistics"></a>
Dispersy uses several types of statistics (defined in dispersy/statistics.py):

* MessageStatistics
* DispersyStatistics
* CommunityStatistics
* RuntimeStatistics
* [BarterStatistics](#barterstatistics)

These objects can be used to record statistics for Dispersy or a community. They are stored in memory and reset when Tribler restarts. Statistics are defined in the constructor as variables. For incrementing the value of a record in a dictionary associated with 'key', use `Statistics.dict_inc()`.

## BarterStatistics<a name="barterstatistics"></a>(Bartercast4)
The BarterCommunity allows peers to gather interaction statistics from other peers in the network.

### Usage
BarterStatistics are loaded in `Tribler.community.bartercast4.statistics._barter_statistics`. _barter_statistics can be imported and used in other files in Tribler. Use _barter_statistics.dict_inc_bartercast(type, peer, value) to increment statistics.

### Database
Bartercast statistics are stored as (_peer, type, value, date_) quadruples in a separate database statistics.db in the sqlite Dispersy output directory. Note that _peer_ is the communicating peer. Together with the %PEER_ID% of the local peer, these quadruples describe an interaction between two peers.

### Persistence
The database is loaded upon initialization of the BarterCommunity and persisted when the community is unloaded using `BarterCommunity.persist()`. In addition, the bartercast statistics are persisted every `Tribler.community.bartercast4.community.BARTERCAST_PERSIST_INTERVAL` seconds (default = 120).

### Statistic Types
`Tribler.community.bartercast4.community.BartercastStatisticTypes` enumerate all existing bartercast statistic types. 
The following types of statistics currently exist:
* TORRENTS_RECEIVED
 * Recorded in `Tribler.community.channel.community.ChannelCommunity._disp_on_torrent`
* TUNNELS_CREATED
 * Recorded in `Tribler.community.tunnel.tunnel_community.TunnelCommunity.create_circuit`
* TUNNELS_BYTES_SENT
 * Recorded in `Tribler.community.tunnel.tunnel_community.TunnelCommunity.increase_bytes_sent`
* TUNNELS_RELAY_BYTES_SENT
 * Recorded in `Tribler.community.tunnel.tunnel_community.TunnelCommunity.increase_bytes_sent`
* TUNNELS_EXIST_BYTES_SENT
 * Recorded in `Tribler.community.tunnel.tunnel_community.TunnelCommunity.increase_bytes_sent`
* TUNNELS_BYTES_RECEIVED
 * Recorded in `Tribler.community.tunnel.tunnel_community.TunnelCommunity.increase_bytes_received`
* TUNNELS_RELAY_BYTES_RECEIVED
 * Recorded in `Tribler.community.tunnel.tunnel_community.TunnelCommunity.increase_bytes_received`
* TUNNELS_EXIST_BYTES_RECEIVED
 * Recorded in `Tribler.community.tunnel.tunnel_community.TunnelCommunity.increase_bytes_received`

These can all be accessed using e.g., `BartercastStatisticTypes.TORRENTS_RECEIVED`. If you want the name of the type from the integer, use `BartercastStatisticTypes.reverse_mapping[type]`.

### Sharing statistics
Members of the BarterCommunity can request statistics from each other, using the stats-request message. For example usage, see `Tribler.community.bartercast4.community.BarterCommunityCrawler`.
The stats-response messages returns the top_n (= top n-n/2 + n/2 randomly selected interactions to prevent 'starvation') of the requested bartercast statistic. 

### Crawling statistics
`Tribler.community.bartercast4.community.BarterCommunityCrawler` implements a crawler for the BarterCommunity. This crawler attaches stats-request messages to every introduction_response, so it requests the top n statistics (for all types) from every peer it gets introduced for. For _x_ BartercastStatisticTypes, _x_ stats-request messages are being sent.
Upon receival of the stats-response message, the interactions are stored in the interaction_log database table.

The crawler is also implemented as a twistd plugin that can be executed from the command line:

```
PYTHONPATH=~/%workspace%/tribler/
STATEDIR=/tmp/outputdir/
mkdir -p $STATEDIR/sqlite/
cd tribler/twisted
twistd --logfile=$STATEDIR/crawler.log --pidfile=$STATEDIR/crawler.pid --nodaemon bartercast_crawler --statedir=$STATEDIR 
```