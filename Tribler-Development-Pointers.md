# Statistics
Dispersy uses several types of statistics (defined in dispersy/statistics.py):

* MessageStatistics
* DispersyStatistics
* CommunityStatistics

These objects can be used to record statistics for Dispersy or a community. They are stored in memory and reset when Tribler restarts. Statistics are defined in the constructor as variables. For incrementing the value of a record in a dictionary associated with 'key', use Statistics.dict_inc().

