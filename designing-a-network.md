Back to [[Lab 4.1 Small Enterprises]]  
---
Commands to navigate different modes on a Cisco Switch / Router  
* _exit_ -- exits current mode
* _enable_ -- enters enable mode
* _show run_ -- shows running configuration
* _write_ -- saves changes to startup configuration
* _setup_
 --------------------------------------------------------------------- 
How to add VLANs to a switch's database

* Open _config_ tab on the switch
* Enter the VLAN number and name you wish to add to the switch
* Click _Add_  
---------------------------------------------------------------------------
How to add and configure VLANs on a switch  
(_Only do this after VLANs have been added to the switch's database_)
* (from "config" mode) _interface range FastEthernet 0/x-y_ (where x is the first port and y is the last port)
* (automatically enters you into "config-if-range" mode) _switchport access vlan x_ (where x is the VLAN you wish to add)
-----------------------------------------------------------------------
How to set up access and trunk ports on a switch 
* On the switch of your choosing, pick a connection interface that you want to make a trunk port
* Click the drop-down menu that currently says "access" and switch that to "trunk"
* Assign the appropriate VLANs
----------------------------------------------------
How to enable Routing:
```
(config)ip routing (turns on routing on multilayer switches)
(config)interface vlan 100 (brings you into vlan interface config mode)
(config-if)ip address 10.25.100.1 255.255.255.0 (set the ip address of 10.25.100.1 for vlan 100 on a routing switch)
NOTE: This only needs to be set on the router-switch acting as the gateway for the vlan
```