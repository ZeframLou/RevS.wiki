## Intro
This document list the things you need to implement in your server.

## Client bootstrapping
When a client bootstraps,it asks the server for some random chosen neighbors.  
Message format: **ID{BOOTSTRAP}|ARG{deviceHash[;]localPublicIP[;]localPrivateIP}**  
Then,the server responds with a list of neighbors.  
Message format: **ID{IPLIST}|ARG{deviceHash|publicIP,privateIP|isOnline[;]deviceHash|publicIP,privateIP|isOnline[;]deviceHash|publicIP,privateIP  
|isOnline...}**  
The **deviceHash** is a SHA-1 value generated from this:"publicIP,privateIP".  
Because that the server doesn't know if a client is online,you can just fill the"isOnline"s with "1".

## Add client info
When a client bootstraps,the server should record the client's information for other clients to acquire.The information needed are all sent in the bootstrapping message(see above),so your server only have to save them.

## NAT hole punching
Because that a large number of clients are behind NATs,RevS uses NAT hole punching technique to bypass the NAT,allows direct connection between the clients.(Learn more about it at [here](http://www.brynosaurus.com/pub/net/p2pnat/) and [here](http://tools.ietf.org/html/rfc5128))  
When a client wants to send messages to another client,    

1. It sends a message to the server.    
Message format: **ID{CONS}|ARG{localPublicIP[;]localPrivateIP[;]remotePublicIP[;]remotePrivateIP}**  
2. The server sends a message to the remote client and the requester.    
Message format: **ID{CONC}|ARG{requesterPublicIP[;]requesterPrivateIP}**  

and thats all the server does in NAT Hole punching.