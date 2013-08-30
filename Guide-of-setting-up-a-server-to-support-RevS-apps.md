##Intro
This document list the things you need to implement in your server.

##Client bootstrapping
When a client bootstraps,it asks the server for some random chosen neighbors.Message format: **ID{BOOTSTRAP}|ARG{deviceHash[;]localPublicIP[;]localPrivateIP}**  
Then,the server responds with a list of neighbors.Message format: **ID{IPLIST}|ARG{deviceHash|publicIP,privateIP|isOnline[;]deviceHash|publicIP,privateIP|isOnline[;]deviceHash|publicIP,privateIP|isOnline...}**  
The **deviceHash** is a SHA-1 value generated from this:"publicIP,privateIP".  
Because that the server doesn't know if a client is online,you can just fill the"isOnline"s with "1".

##Add client info
When a client bootstraps,the server should record the client's information for other clients to acquire.