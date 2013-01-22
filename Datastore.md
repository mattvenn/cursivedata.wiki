The datastore object stores historical data and has methods to select fresh data and then mark it read.
They are used by [[generators]] to create the pictures.
Data is presented as a List of Dicts. Each entry in the list has a timestamp, and some data values. If it's from a COSM source, there will be only one value, called "value".

Data stores have:
* historic data - everything which has been input, with timestamps
* current data - data which has not yet been used. After it's used, it gets added to the historic data
* a "fresh" flag. This is true if there is new data in current data.

The sequence is as follows:
* a data store starts with no data
`(current=[], historic=[], fresh=false)`
* when some data is added, it becomes "fresh", and the data goes into current data.
`(current=[d1], historic=[], fresh=true)`
* the [[Pipeline]] associated with this DataStore may now try and run.
    * If it can run, it does, and the "current" data is added to the historic data, and current data is cleared.
`(current=[], historic=[d1], fresh=false)`
    * If it can't , the data stays in current data, but the store stops being fresh - all the data in it has been examined if not used:
`(current=[d1], historic=[], fresh=false)`
