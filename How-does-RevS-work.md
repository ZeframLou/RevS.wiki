#Messaging
The essential part of RevS is P2P messaging.Unlike P2P messaging many P2P applications,RevS's messaging has a very low value of failure.That's because RevS adopts a variety of direct communicating methods.  
You see,the biggest enemy a P2P implementation has to defeat is the routers,or to be exact,the Network Address Translators(NATs).These little devils don't allow devices from the outside start a connection with devices inside the NATs' private networks.So we must work a way around it.

##NAT port mapping
NAT port mapping is a protocol created by Apple Inc.Basically,it allows an outside device start a connection with an inside device.It's really great,it's supported by about all major router companies,it's simple,it just works.But still,there are people who doesn't want to get rid of their decade-old routers,and you wouldn't want to tell them "Get a new router".That's why we have other means.

##NAT Hole Punching
NAT Hole Punching is just let two devices send a message to each other at the same time,and confuse the routers.To learn more about it,see [here](http://www.brynosaurus.com/pub/net/p2pnat/) and [here](http://tools.ietf.org/html/rfc5128).This is part of the reason why you need a server.Don't worry,only a handful of people would have routers this old.

##Server Relaying
The two methods above should cover about 99% of the users.But,just to be safe,we have a backup plan for our backup plan:server relaying.Server relaying is just as the name says:using a server as a message relayer.Couldn't be simpler.

#Downloading & uploading
When you are building an P2P application,it would be a dumb idea to upload and save all the datas on the server.But where else can you put them?Well,RevS puts all the data on other clients and the local storage.