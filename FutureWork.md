Here are a few things to keep our eyes on:

Secure ZMQ:
* Salt: https://github.com/thatch45/salt The ZMQ secure pub/sub spec is based on it too: http://www.zeromq.org/topics:pubsub-security.  
* tcpcrypt:  http://groups.google.com/group/sage-devel/browse_thread/thread/4e64f206fe980ebd
* ssh tunnels

Interacts:
* using jsxgraph?  See gh-197, http://jsxgraph.uni-bayreuth.de/wiki/index.php/Circles_on_circles, http://sage.cs.drake.edu/home/pub/81/, and http://sage.cs.drake.edu/home/pub/79/
* jquerymobile is released: http://jquerymobile.com/.  We should look at switching to that for interacts instead of jqueryui.  See also gh-78.

Communication:
* socket.io is a javascript library that allows for a variety of smarter communication that simple polling. See also https://groups.google.com/forum/#!topic/sage-notebook/JbJSULEX3hA

Files:
* We could have drag-and-drop uploading: http://blueimp.github.com/jQuery-File-Upload/