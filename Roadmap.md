Going forward, here are some areas that we need to explore:

1. Implement stats or analytics of some type.  Google analytics seems like it won't work very well in the embedding scenario.  We can use pyzmq to add a [zmq logger](http://zeromq.github.com/pyzmq/logging.html) (so we get asynchronous logging).  Getting nice graphs and things from this is something else.

2. Extensive load-testing.  We don't seem to be able to handle huge load yet.  We're still rebooting 4-5 times a day because of 30-second timeout errors (with one server)

3. Also, we should figure out the right HAProxy settings to load balance across several tornado servers.  Currently, it seems like we have problems with the sessions getting mixed up between backends.  There are lots KeyErrors where a session can't find a kernel or something.

4. Get something like nginx to server static files.

5. (Lower priority: ) Move interact improvements back to sage notebook

6. Experiment with better interacts using the global dict that notifies of variable changes.