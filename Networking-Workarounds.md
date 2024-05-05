# About

Workarounds for users that are unable to configure their network.

# Transmitic: Reverse Connection

Transmitic has a built-in feature called "Reverse Connection".  
When turned On, instead of users connecting _to you_, you connect _to them_ periodically.  
However, your users cannot have networking limitations either, or else your connection to them will not work.  
"Reverse Connection" can be enabled in the "My Shared" tab.  

# chisel: Use a cloud VM to tunnel incoming connections

## About

[chisel](https://github.com/jpillora/chisel) is a tool that can be deployed to a cloud VM to create a reverse proxy, and tunnel incoming connections to your device.  
Users would set your IP to be that of your cloud VM, and those incoming connections will be forwarded to Transmitic.  
Even if you are unable to configure your router, this method should still work.  

This guide uses examples with a server running on Ubuntu and the client running on Windows.

## Get a cloud VM

Get a VM in the cloud from a provider like [Digital Ocean](https://m.do.co/c/31e424c40b15).  
The above link is a referral link which will give you $200 in credits, and helps support Transmitic.

## Setup chisel server

1. ⚠️ Note: This will use the bandwidth of the cloud VM. Watch out for limits and costs. All Users downloading _from you_ will go through this VM.
1. Get the IP address of your cloud VM. You'll need it in the Setup chisel client section.
1. Download [chisel](https://github.com/jpillora/chisel/releases) e.g. `$ wget https://github.com/jpillora/chisel/releases/download/v1.9.1/chisel_1.9.1_linux_amd64.gz`
1. Extract chisel e.g. `$ gzip -d ./chisel_1.9.1_linux_amd64.gz`
1. Decide on a username and password in order to access chisel.
1. Decide on a port for the chisel server e.g. 8000
1. Start chisel `$ ./chisel_1.9.1_linux_amd64 server --port 8000 --reverse --auth=myUserName1:myPassword2`
1. chisel is now running and waiting for a chisel client to connect.

## Setup chisel client

1. Download chisel https://github.com/jpillora/chisel/releases
1. Extract chisel.
1. Transmitic: Get your "My Shared" Port. e.g. 45454
1. Transmitic: In "My Shared" you must set "Ignore Incoming IP" to On. All incoming IPs will appear to Transmitic as your cloud VM IP.
1. Transmitic: Turn Sharing on to "Internet".
1. Start chisel. Here is the command, with a real sample below `$ .\chisel.exe client --auth=myUserName1:myPassword2 $CLOUD_VM_IP:$CHISEL_SERVER_PORT R:$TRANSMITIC_PORT:127.0.0.1:$TRANSMITIC_PORT`
1. `$ .\chisel.exe client --auth=myUserName1:myPassword2 143.110.232.203:8000 R:45454:127.0.0.1:45454`
1. chisel is now connected to the chisel server, and the traffic is forwarded to Transmitic.
1. The IP you give to Users should be your cloud VM IP and chisel server port e.g. 8000
1. Note: If you want to download from users, they also need to set "Ignore Incoming IP" to On. This is because they connect to your cloud server IP, but when you connect to them, it's from your actual IP.