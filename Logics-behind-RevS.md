##Intro
This wiki page describes the logics behind RevS.If you want to build your own implementation,you should read this page thoroughly.Of course,if you have better ideas,you can edit this page,add them,and build your implementation upon it.  
RevS uses APS(Adaptive Probabilistic Search) as its search algorithm.See this [Link](http://drum.lib.umd.edu/bitstream/1903/1263/1/CS-TR-4451.pdf) to learn more.

##Joining and leaving the network

###Joining
1. RevS asks your server for a list of random chosen neighbors if the local list doesn't exist.The server returns a message like this: **ID{IPLIST}|ARG{deviceHash1|publicAddress1,privateAddress1|isOnline[;]deviceHash2|publicAddress2,privateAddress2|isOnline[;]deviceHash3|publicAddress3,privateAddress3|isOnline...}**  
The **deviceHash** is the SHA-1 value of **publicAddress,privateAddress** .                                                                                                                         
2. RevS sends a message to all of the neighbors,telling them that this device is online.Format: **ID{JOIN}|ARG{deviceHash[;]localPublicAddress[;]localPrivateAddress}** .    
In case that the device's address has changed since last time,the device also sends the message to the server.

###Leaving
RevS sends a message to all of the neighbors,telling them that this device is offline.Format: **ID{QUIT}|ARG{deviceHash[;]localPublicAddress[;]localPrivateAddress}** .

##Downloading
1. The local device sends a message to **K** neighbors(K defined in RSConstants.h)with the highest probability value.Format: **ID{S}|ARG{requesterPublicIP[;]requesterPrivateIP[;]localPublicIP[;]localPrivateIP[;]fileName[;]timeToLive}** .
2. The remote device checks if it has the requested file.
 * If it has the file,then it sends a message to the requester telling that it has the file.Format: **ID{HASFILE}|ARG{fileName[;]localPublicAddress[;]localPrivateAddress}** .Then,it sends another message to the previous sender of the search query,increases the probability value on this path.Format: **ID{INC}|ARG{probabilityIndexIncreaseAmount[;]localPublicAddress[;]localPrivateAddress}** .
 * If it doesn't have the file,it passes the query to **K_NEIGHBOR** neighbors with the highest probability value,returns to step 1.
3. The device receives the "HASFILE" message and sends a message to ask for the file.Format: **ID{DFILE}|ARG{fileName[;]localPublicAddress[;]localPrivateAddress}** .
4. The remote device sends the file's data.Format: **ID{FILE}|ARG{fileName[;]dataString}** .Then the device saves the data in STORED_DATA_DIRECTORY(See in RSConstants.h).

##Uploading
1. The local device sends a message to **K_UPLOAD** neighbors(Defined in RSConstants.h),telling them to ask for the file.Format: **ID{UFILE}|ARG{fileName[;]localPublicAddress[;]localPrivateAddress[;]timeToLive}** .
2. The remote devices replie the message.Format: **ID{ASKFILE}|ARG{fileName[;]localPublicAddress[;]localPrivateAddress[;]timeToLive}** .
3. The local device sends the file's data to the remote devices.Format: **ID{SENDFILE}|ARG{fileName[;]dataString[;]timeToLive[;]localPublicAddress[;]localPrivateAddress}** .
4. The remote devices save the file,pass the file to their neighbors,returns to step 1 until the **timeToLive** turns to zero.

##Server
Though RevS adopts P2P,RevS still needs a server to function.But,the server is only needed when a device is bootstrapping.You can also use your server for other purposes,like sending push messages.

##UDP Hole Punching
Because that a large number of clients are behind NATs,RevS uses NAT hole punching technique to bypass the NAT,allows direct connection between the clients.(Learn more about it at [here](http://www.brynosaurus.com/pub/net/p2pnat/) and [here](http://tools.ietf.org/html/rfc5128))  
When a client wants to send messages to another client,    

1. It sends a message to the server.    
Message format: **ID{CONS}|ARG{localPublicIP[;]localPrivateIP[;]remotePublicIP[;]remotePrivateIP}**  
2. The server sends a message to the remote client and the requester.    
Message format: **ID{CONC}|ARG{requesterPublicIP[;]requesterPrivateIP}**    
3. The requester and the remote client,sends a message to each other at the same time,therefore establishing the connection.  
Message format: **ID{PHOLE}|ARG{localPublicAddress[;]localPrivateAddress}**
