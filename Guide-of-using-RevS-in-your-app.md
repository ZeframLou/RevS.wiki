##Intro
Welcome.I'm glad you chose to adopt RevS.The API of RevS is very easy to use.The following is the guide to use RevS in your app.

##Adding RevS to your project
To add RevS to your project
 * Add all the files in RevS in your project
 * Link Security.framework and CFNetwork.framework to your project
 * Import RevS.h  

And then you're done.

##Initialize
    [RSClient join];//Join the network
    [RSDownload addDelegate:self];//Add delegate and start listening download requests
    [RSUpload addDelegate:self];//Add delegate and start listening upload requests
    [RSPortMapper addMapperWithPort:MESSAGE_PORT];
    [RSPortMapper start];//Start the NAT Port Mapper
    

##Download
    [RSDownload downloadFile:fileName];
    
###Download Delegate
    - (void)didDownloadFile:(NSString *)fileName
    {
        //Do stuff with the downloaded file
        //All files are stored in the STORED_DATA_DIRECTORY.See RSConstants.h and change it if you want.
    }
    
##Upload
    [RSUpload uploadFile:fileName];
    
###Upload Delegate
    - (void)didUploadFile:(NSString *)fileName
    {
        //Do stuff
        //All files are stored in the STORED_DATA_DIRECTORY.See RSConstants.h and change it if you want.
        //NOTE:this method is called when the upload request was received by someone and asked for this file.
        //It doesn't necessarily means that the upload was succeeded.
    }
    
##Messaging

###Initialize
    RSMessenger *messenger = [RSMessenger messengerWithPort:port delegate:self];
    
###Send message
    [messenger sendUdpMessage:message toHostWithPublicAddress:publicAddress privateAddress:privateAddress tag:tag];//All messages are encrypted with AES-256,so you need to decrypt the received  
    data using the decryptData:withKey: method.Don't forget to change the code defined in RSConstants.h

###Message delegate
    - (void)messenger:(RSMessenger *)messenger didRecieveMessageWithIdentifier:(NSString *)identifier arguments:(NSArray *)arguments tag:(NSInteger)tag
    {
        NSString *message = [NSData decryptData:data withKey:MESSAGE_CODE];//Don't forget to change the code defined in RSConstants.h
        //The tag argument is for your own convenience,you can use it as an array index,identifier,etc.
    }
    - (void)messenger:(RSMessenger *)messenger didSendMessage:(NSString *)message toPublicAddress:(NSString *)publicAddress privateAddress:(NSString *)privateAddress tag:(NSInteger)tag
    {
        //Do stuff
    }

##Network actions
###Join the network
    [RSClient join];

###Leave the network
    [RSClient quit];

##Server
    [RSServer start];
    [RSServer stop];
###Server Delegate
    - (void)serverDidRecieveMessageWithIdentifier:(NSString *)identifier arguments:(NSArray *)arguments
    {
        //Do stuff
    }
##Sharing data between apps
All messages sent by RevS are AES-256 encrypted.If you want to let your app share data with another RevS app,you would need to contact the developer of that app and share the encryption code.You can also use the same code in your different apps,in order to create a bigger P2P network.