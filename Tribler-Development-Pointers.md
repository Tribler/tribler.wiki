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

**Privatesearch**: TODO

**Privatesemantic**: TODO

**Privatesocial**: TODO

**Search**: TODO

**Template**: Template community files.

**Tunnel**: Auto-joined by all Tribler users. Used to send and retrieve files anonymously using a Tor-like protocol (see XX). 

## Generating a master member key
Every community has a unique master member key (i.e. it's community ID). You can generate it by running createkey.py in the tool folder of the dispersy repository (note: set PYTHONPATH to %WORKSPACE%/tribler/Tribler):

    ./tool/createkey.py high

Createkey can create keys of various strength, run ```./tool/createkey.py -h``` to see all.

# Statistics<a name="statistics"></a>
Dispersy uses several types of statistics (defined in dispersy/statistics.py):

* MessageStatistics
* DispersyStatistics
* CommunityStatistics

These objects can be used to record statistics for Dispersy or a community. They are stored in memory and reset when Tribler restarts. Statistics are defined in the constructor as variables. For incrementing the value of a record in a dictionary associated with 'key', use `Statistics.dict_inc()`.

## Persistence
_Note: currently only available in the bartercast branch of corpaul/Tribler repository!_
Recently the possibility of persisting statistics was implemented. Statistics can be persisted in a database named statistics.db (usually inside ~./Tribler/sqlite) using `Statistics.persist()`. A statistic is then stored as a pickled object in the database. You can specify the number of times `persist()` has to be called before a write is actually performed. This can be useful to keep the number of writes low for statistics that are updated often (but do not necessarily require hard consistency).

You can reload the object when Tribler starts by editing the corresponding initialization of the statistic variable in the constructor using `Statistics.load_statistic()`, e.g.:

    class DispersyStatistics(Statistics):
        def __init__(self, dispersy):
            self.load_bartercast()

        @call_on_reactor_thread
        def load_bartercast(self):
            self.bartercast = self.load_statistic(self._dispersy, u"bartercast")

Make sure to use the call_on_reactor_thread decorator because otherwise Tribler will complain that the database should be called from another thread.

## Collecting CommunityStatistics
Each channel has a CommunityStatistics object. A CommunityStatistics object lives as long as the channel is open. If you want to persist these statistics, you can store the objects one by one in the database. Another option is to merge them inside DispersyStatistics when the community closes. This happens in `dispersy.detach_community()`. 

## Bartercast statistics
Currently, the CommunityStatistics.bartercast dictionary is persisted in the database. So if you want a quick fix for persisting your statistic, add it to this dictionary :)