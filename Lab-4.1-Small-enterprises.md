This lab consisted of everything we had done up to this point in packet tracer.  
## Planning Process:  
* Create VLAN table with headings including VLAN ID, VLAN name, Number of hosts needed, Network address, Subnet Mask, Default Gateway, and DHCP pool ranges.
---
## Designing the network: 
* Set up in layers so it's easily viewable 
* Use 2960 switches on core and edge layers
* Border layer should use a 3560 multilayer switch
---
## Build process:  
* Enable routing on Border layer multilayer switch (_ip routing_) 
* Add VLANs to multilayer switch
* Add IPs to VLAN interfaces
* First three FE ports should be trunk ports with all VLANs 
* All of these steps are covered in [[designing a network]]
## DHCP related stuff:  
* Configure the DNS server  
[[DHCP in packet tracer]] 
---  
## Configuring DNS:
* Assign the gateway xx.xx.x.1
* Static IP should be in the range of networking services vlan (in this case xx.xx.6.x)
* Make sure Subnet mask is correct
* Service -> DNS
  * Turn DNS Service ON
  * Name: dhcp.fifty-four.com
  * Address 10.54.6.2 (address of DHCP server)
  * Type: A Record  
Repeat for ns.fifty-four.com but set Address to IP of DNS server  
* Go back to DHCP server -> services -> DHCP
  * Input DNS server address under DNS Server for all server pools + click save
  * On all endpoint machines change Gateway/DNS IPv4 from DHCP to static and back to DHCP to reset connection