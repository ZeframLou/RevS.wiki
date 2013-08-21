##Intro
This wiki page describes the logics behind RevS.If you want to build your own implementation,you should read this page thoroughly.Of course,if you have better ideas,you can edit this page,add them,and build your implementation upon it.

##Joining and leaving the network

###Joining
1. RevS asks your server for a list of random chosen neighbors if the local list doesn't exist.Format: **Address1,isOnline;Address2,isOnline;Address3,isOnline...**
2. RevS sends a message to all of the neighbors,telling them that this device is online.Format: **JOIN_Address** .

###Leaving
RevS sends a message to all of the neighbors,telling them that this device is offline.Format: **QUIT_Address** .

##Downloading
RevS uses APS(Adaptive Probabilistic Search) as its search algorithm.See this [Link](http://drum.lib.umd.edu/bitstream/1903/1263/1/CS-TR-4451.pdf) to learn more.

1. RevS sends a message to **K** neighbors(K defined in RSConstants.h)with the highest probability value.Format: **S_requesterIP;localAddress;fileName;timeToLive** .
2. The remote device checks if it has the requested file.
 * If it has the file,then it sends a message to the requester telling that it has the file.Format: **HASFILE_fileName;localAddress** .Then,it sends another message to the previous sender of the search query,increases the probability value on this path.Format: **INC_increaseAmount;localAddress** .
 * If it doesn't have the file,it passes the query to **K_NEIGHBOR** neighbors with the highest probability value,formatted like the one described in (1).
3. The device receives the "HASFILE" message and sends a message to ask for the file