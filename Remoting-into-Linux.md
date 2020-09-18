*Configure your DHCP VM to be within the LAN and yourname.local domain

**Network Connectivity Test!**
1. Login in your DHCP VM as your named admin user
2. Ping google.com
3. Ping ad01 and fw01

Before we can begin remoting, make sure the DHCP vm is in the PTR records for the network. 

You can test this by:
> In your WKS01: ping -n 1 dhcp01-name

**ASSUMING DIRECT CONTROL**

In your WKS01 vm, open a power shell.
Then run the following command:
> ssh name@dhcp01-name

