## STANDARD ACL

To set up a standard access list

```
device(config)# ip access-list standard [acl name]
device(config-std-nacl-Net1)# deny host 10.157.22.26 
device(config-std-nacl-Net1)# deny 10.16.4.0 0.0.0.255
device(config-std-nacl-Net1)# permit/deny any 
```
Then apply it to the interface neccessary:
```
device(config)# int eth 1/1 
device(config-if-e10000-1/1)# ip access-group [acl name] in
```
use in or out at the end of line two depending on:  
  
In–when you are running traffic coming INTO the interface through an ACL.  
Out–when you are running traffic leaving the interface through an ACL.  

---

## EXTENDED ACL
Create the access list:  
```
(config)# ip access-list extended MYACL  
(config-nacl-myacl)#deny tcp host 10.0.0.2 host 10.0.1.2 eq 80   
(config-nacl-myacl)# deny tcp 10.0.0.0 0.0.0.255 10.0.1.0 0.0.0.255 eq 23   
(config-nacl-myacl)# permit ip any any  
```
Again, apply it to the interface of choice:
```
(config)# interface fastEthernet 0/0 
(config-if)# ip access-group MYACL in
```
and use in/out respectively