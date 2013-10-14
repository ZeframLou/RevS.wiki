#Fundamentals
##Messaging
The essential part of RevS is P2P messaging.Unlike P2P messaging many P2P applications,RevS's messaging has a very low value of failure.That's because RevS adopts a variety of direct communicating methods.  
You see,the biggest enemy a P2P implementation has to defeat is the routers,or to be exact,the Network Address Translators(NATs).These little devils don't allow devices from the outside start a connection with devices inside the NATs' private networks.So we must work a way around it.

###NAT port mapping
NAT port mapping is a protocol created by Apple Inc.Basically,it allows an outside device start a connection with an inside device.It's really great,it's supported by about all major router companies,it's simple,it just works.But still,there are people who doesn't want to get rid of their decade-old routers,and you wouldn't want to tell them "Get a new router".That's why we have other means.

###NAT Hole Punching
NAT Hole Punching is just let two devices send a message to each other at the same time,and confuse the routers.To learn more about it,see [here](http://www.brynosaurus.com/pub/net/p2pnat/) and [here](http://tools.ietf.org/html/rfc5128).This is part of the reason why you need a server.Don't worry,only a handful of people would have routers this old.

###Server Relaying
The two methods above should cover about 99% of the users.But,just to be safe,we have a backup plan for our backup plan:server relaying.Server relaying is just as the name says:using a server as a message relayer.Couldn't be simpler.

##Downloading & uploading
When you are building an P2P application,it would be a dumb idea to upload and save all the datas on the server.  
But where else can you put them?  
Well,RevS uploads all the data to other clients.And when you want to download your file,RevS just search through the clients for the file.RevS adopts Weighted Adaptive Probabilistic Search(W-APS) as the search algorithm for downloading.See this [link](http://drum.lib.umd.edu/bitstream/1903/1263/1/CS-TR-4451.pdf) to learn more about it.

##Joining & leaving the network
It's really simple.When a device joins the network,it simply send a message to all its neighbors to let them know that this device is online and ready for use.Leaving the network is pretty much the same.

##Servers
RevS is a P2P library(obviously),so why in the world does it need a server?  
First of all,it's required for bootstrapping the clients.It means let a client get hold of a bunch of other clients' addresses,so it can contact them and therefore,join the network.To do this,we would need some sort of catalog of all the clients' informations.And the answer?Servers.BitTorrent use them,Gnutella use them.I doubt that there are better solutions.  
The second reason was already mentioned above.Because some people use old routers,a server is required to help clients start connections or relay messages.
Third and the last,with a server,you can have a bit more control over the network as the administrator.You have the addresses of all the clients,so it's kind of handy.

#Other details
##Pinpointing in private networks
RevS only uses one port to communicate.But this becomes a problem when there are multiple devices running RevS applications in one private network.They all use one public socket,and messages could be sent to wrong clients.So what could we do?Well,all we need to know is the receiver's address in the private network,and when the message is sent to the wrong client,that client just reads the receiver's private address,and resend this message to the actual receiver.

##Encryption
Every message sent by RevS applications is encrypted using AES-256.So it's highly unlikely that somebody would illegally decrypt it.It's very secured.