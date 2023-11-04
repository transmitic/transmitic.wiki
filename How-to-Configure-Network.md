# About

This page will help you configure your network so that user's can connect to you.  
This might seem overwhelming, but it's not, don't worry.  

# Before Getting Started: Blockers

Review some of these blockers before getting started.

## Blocker: Carrier-grade NAT

A [Carrier-grade NAT](https://en.wikipedia.org/wiki/Carrier-grade_NAT) (CGNAT) is like a router that an ISP uses for an entire neighborhood.  
For Transmitic to work in an ideal scenario, you need to open ports on your router. But if you're behind a CGNAT, it's like a router you cannot configure.  
If you're behind a CGNAT, users will most likely be _unable_ to connect to you directly.  
See the [Networking Workarounds](https://github.com/transmitic/transmitic/wiki/Networking-Workarounds) page for help.

## Blocker: No Access to Router or OS Firewall

If you are unable to access your router settings and/or the firewall settings on your device, users will most likely be _unable_ to connect to you directly.  
See the [Networking Workarounds](https://github.com/transmitic/transmitic/wiki/Networking-Workarounds) page for help.  

# Finding Your Public IP Address

People need your IP Address to directly connect to you.  
Search online for "what is my IP".  
It will be a number separated with dots e.g. `172.217.1.110`  
Share your IP address with people you want to share with.  

# Opening/Forwarding a Port

This part might seem difficult, but it's not.  
A port is used with an IP address to direct internet connections to software (like Transmitic).  
We need to forward a port from your router that is getting incoming connections, and direct it to your device running Transmitic.

## Router: Login to your Router

In your browser, login to your router.  One of the following urls should give you access.  If they do not, check your router's manual to find the correct address.

1. http://192.168.0.1
1. http://192.168.1.1
1. http://192.168.50.1

## Find your Device's IP address

You have your Public IP Address which is for your entire network, but each device on your network also as an IP address that's used within your network.  
These devices will have an IP address that start with `192.`  

### Router: Using the Router
Once you're logged into your router there should be a page that shows you all devices connected to your network and their IP address.  Get the IP address of your device.

### Device: Using local commands

Alternatively, you can run a command on your device that gives you your IP.

On Windows run `ipconfig`.  
Look for your Network device e.g. `Wireless LAN adapter Wi-Fi`  
Then look for the `IPv4 Address` line. Your IP is on that line e.g. `192.168.86.34`

## Router: Find the page to Forward Ports

Look for pages that say something like following

1. Port Forwarding
1. NAT Forwarding
1. Virtual Servers

## Router: Forward the port

You need to add a new entry. 

Internal Port: `TRANSMITIC MY SHARED PORT`  
External Port: `TRANSMITIC MY SHARED PORT`  
Protocol: `TCP`  
Internal IP Address: `YOUR DEVICE'S IP ADDRESS`  

Sample  
Internal Port: `45454`  
External Port: `45454`  
Protocol: `TCP`  
Internal IP Address: `192.168.86.34`  

Your port is now forwarded!  Users should be able to download from you.