#Intro
Welcome.I'm glad you chose to adopt RevS.RevS is very easy to use.The following is a guide to use RevS in your app.

##Should you use RevS?
RevS is great and all,but it's not suited for everyone.RevS and other P2P stuff are for applications/online services that is or will be great(in user amount).For example,if you just want to build a simple blog or a small forum,using P2P is a bit too much.But if you want to build something as big as Facebook or Twitter,using P2P could really help you a lot.You could spend little money to support a gigantic online service.So,decide whether to use RevS based on what you are going to build,and make it right.

##Adding RevS to your project
To add RevS to your project
 * Add all the files in RevS in your project
 * Link Security.framework and CFNetwork.framework to your project
 * Import RevS.h  

And then you're done.

##Sharing data between apps
All messages sent by RevS are AES-256 encrypted.If you want to let your app share data with another RevS app,you would need to contact the developer of that app and share the encryption code.You can also use the same encryption code in different apps you made,in order to create a bigger P2P network.

#Code snippets
##Initialize
    [RSClient join];//Join the network
    [RSDownload addDelegate:self];//Add delegate and start listening download requests
    [RSUpload addDelegate:self];//Add delegate and start listening upload requests

##Download
    [RSDownload downloadFile:fileName];
    
###Download Delegate
    - (void)didDownloadFile:(NSString *)fileName fromPublicAddress:(NSString *)publicAddress privateAddress:(NSString *)privateAddress
    {
        //Do stuff with the downloaded file
        //All files are stored in the STORED_DATA_DIRECTORY.See RSConstants.h and change it if you want.
    }
    
##Upload
    [RSUpload uploadFile:fileName];
    
###Upload Delegate
    - (void)didUploadFile:(NSString *)fileName toPublicAddress:(NSString *)publicAddress privateAddress:(NSString *)privateAddress
    {
        //Do stuff
        //All files are stored in the STORED_DATA_DIRECTORY.See RSConstants.h and change it if you want.
        //NOTE:this method is called when the upload request was received by someone and asked for this file.
        //It doesn't necessarily means that the upload was succeeded.
    }
    
##Messaging

###Initialize
    RSMessenger *messenger = [RSMessenger messengerWithPort:port delegate:self];
    [RSMessenger registerMessageIdentifiers: delegate:];
    
###Send message
    [messenger sendUdpMessage:message toHostWithPublicAddress:publicAddress privateAddress:privateAddress tag:tag];//All messages are encrypted with AES-256,so you need to decrypt the received  
    data using the decryptData:withKey: method.Don't forget to change the code defined in RSConstants.h

##Client
###Join the network
    [RSClient join];

###Leave the network
    [RSClient quit];

##Server
###Start
    [RSServer start];
    [RSServer listenForMessagesWithIdentifiers:identifiers];
###Stop
    [RSServer stop];
###Server Delegate
    - (void)serverDidRecieveMessageWithIdentifier:(NSString *)identifier arguments:(NSArray *)arguments
    {
        //Do stuff
    }