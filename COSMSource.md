This is a way to get data from COSM into the system. It sets up a Trigger at COSM, pointing to a REST endpoint. When it recieves data as POST requests at the endpoint, it adds it to the [DataStore] it is linked to.

It's best to set these up through the Pipeline interface.

* feed_id: the ID of the COSM feed it points to (e.g."96779") which comes out of the URL of the feed page (e.g. https://cosm.com/feeds/96779)
* stream_id: the ID (name) of the stream within the feed. It's text (not a number) - on the feed above, there are two streams called "1" and "two"
* api_key: a COSM api key which allows access to the stream. You need full permissions - read is not enough
* url_base: the base of the polarsite website (e.g. "http://mattvenn.net:8080"). Probably should be set automagially
* cosm_url: address of the COSM API, (e.g. "http://api.cosm.com/v2/triggers/")
* add_location: if true, add in the lat/lon to any data recieved
* use_stream_id: If true use the id of the stream as the variable name. If the feed is called "light", this means a point will be something like:
`{'light':3000,'LAT':56.4,'LON':45.3,time...}` if it use_stream_id is true, or `{'value':3000,'LAT':56.4,'LON':45.3,time...}` if it is false. This is to allow the use of multiple COSM streams coming into the same DataStore
* add_feed_title: If true, add the title of the feed to the data as another key/value
* add_feed_id: if true, add the id of the feed to the data

With use_stream_id, add_feed_title, add_feed_id set, data looks like:
`{'light': '747', 'feed_id': 46756, 'feed_title': 'bristol hackspace', 'time': '2013-02-05T23:55:37.950820Z'}`