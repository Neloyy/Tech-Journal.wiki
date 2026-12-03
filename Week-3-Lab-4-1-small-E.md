
## Commands Used:

```
enable
conf t
hostname West-MLS
no ip domain-lookup
ip routing
vlan 50
 name Backbone
vlan 100
 name West-Clinic
vlan 110
 name West-Admin
exit
interface vlan 100
 ip address 192.168.10.1 255.255.255.0
 no shutdown
interface vlan 110
 ip address 192.168.11.1 255.255.255.0
 no shutdown
interface vlan 50
 ip address 192.168.50.1 255.255.255.0
 no shutdown
interface range gi1/0/1 - 2
 switchport trunk encapsulation dot1q
 switchport mode trunk
interface gi1/0/24
 switchport mode access
 switchport access vlan 50
exit
ip route 192.168.20.0 255.255.255.0 192.168.50.2
ip route 192.168.21.0 255.255.255.0 192.168.50.2
ip route 192.168.30.0 255.255.255.0 192.168.50.3
ip route 192.168.31.0 255.255.255.0 192.168.50.3
end
```