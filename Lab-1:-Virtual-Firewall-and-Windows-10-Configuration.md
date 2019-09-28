* In this lab, we followed the steps necessary to achieve a small enterprise network within [[vSphere]]. It was configured using an instance of the [[OPNsense]] firewall software, and an instance of Windows 10 to serve as a client.

Items to Research:
* [[Windows Powershell]]
* [[Revert HTTP]]
* [[RFC1918]]


***

The OpnSense firewall serves as the gateway, handling router services between a LAN and WAN within the vSphere environment. 

1. Make sure Network Adapter 1 is set to the WAN adapter, and Network Adapter 2 is set to the LAN adapter. 
2. Default username and password for OPNSense is: root/Ch@mpl@1n!19
3. Assign interfaces:
    * Select 1 to reassign interfaces
    * Do not configure VLANs now
    * WAN should be em0, LAN should be em1
4. Set Interface IP addresses
    * Select 2 to pick the WAN interface
    * Do not use DHCP
    * Enter assigned LAN address (from spreadsheet): 10.0.17.157 (/24, 255.255.255.0)
    * WAN's upstream gateway is 10.0.17.2, also the nameserver
    * Do not use IPv6, say no to DHCP
    * Use Secure protocol (use HTTPS)
    * Select 2 again to pick the LAN interface
    * No DHCP
    * LAN IP address is 10.0.5.2 (same for every student)
    * Same 24 bit subnet mask (255.255.255.0)
    * There is no upstream LAN gateway, just press enter.
    * Bypass IPv6 config, LAN DHCP Server and do not revert to HTTP.

***
## Windows 10, wks01

1. Make sure that Network Adapter 1 is set to the St. Marie (generally last name) LAN Adapter.

2. For the following step, use the following path: Control Panel > Network and Internet > Network and Sharing Center > Change Adapter Settings > Right click adapter > Properties > Internet Protocol Version 4 (TCP/IPv4)
3. Proceed with installation, then configure IPv4 properties to be the following:
   * Statically use 10.0.5.100 as the IP address,
   * Subnet mask 255.255.255.0
   * Statically use 10.0.5.2 as the DNS server.
4. Also make sure the hostname is set to wks01-nathan (wks01-firstname) 
   * This PC > Properties > Computer name, domain, and workgroup settings > Change Settings
5. Use a browser to navigate to https://10.0.5.2 (DNS server)
   * Remember: username and password is root/Ch@mpl@1n!19
6. Change the default settings on the following screens:
   * System Wizard: General information
       * Hostname:fw1-nathan (fw-firstname)
       * Domain: nathan.local (firstname.local)
   * System Wizard: Configure WAN Interface 
       * RFC1918 Networks: Uncheck "Block private networks from entering via WAN"
   * System Wizard: Set Root Password
       * Remember what you set here, will of course need it later.
   

