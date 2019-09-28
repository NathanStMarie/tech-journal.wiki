## Networking dhcp01
* Make sure the VM has its Network Adapter 1 set to the lastname-LAN adapter. 
* The default password is again, Ch@mpl@1n!19
* Either use the [config file method](https://github.com/NathanStMarie/tech-journal/wiki/CentOS-interface-configuration) or the following nmtui method to setup configure the following settings on dhcp01 (CentOS):
    * IP address and netmask: 10.0.5.3/24
    * Gateway: 10.0.5.2
    * DNS: 10.0.5.5
    * Search Domain: nathan.local
    * Hostname: dhcp01-nathan
* remember to `systemctl restart network`!
* Add a privileged user: [CentOS privileged user](https://github.com/NathanStMarie/tech-journal/wiki/CentOS-granting-user-privileges)

* You should be able to ping google.com, ad01 and fw01.