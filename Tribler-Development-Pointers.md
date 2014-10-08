# Statistics
Dispersy uses several types of statistics (defined in dispersy/statistics.py):

* MessageStatistics
* DispersyStatistics
* CommunityStatistics

These objects can be used to record statistics for Dispersy or a community. They are stored in memory and reset when Tribler restarts. Statistics are defined in the constructor as variables. For incrementing the value of a record in a dictionary associated with 'key', use Statistics.dict_inc().

## Persistence
Recently the possibility of persisting statistics was implemented. Statistics can be persisted in a database named statistics.db (usually inside ~./Tribler/sqlite) using Statistics.persist(). A statistic is then stored as a pickled object in the database.

You can reload the object when Tribler starts by editing the corresponding initialization of the statistic variable in the constructor using Statistics.load_statistic(), e.g.:

    class DispersyStatistics(Statistics):
        def __init__(self, dispersy):
            self.load_bartercast()

        @call_on_reactor_thread
        def load_bartercast(self):
            self.bartercast = self.load_statistic(self._dispersy, u"bartercast")

Make sure to use the call_on_reactor_thread decorator because otherwise Tribler will complain that the database should be called from another thread.