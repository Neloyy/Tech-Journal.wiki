


commands run:

```

enable
configure terminal
hostname MTL-Router
interface fa0/0
 ip address 172.16.20.1 255.255.255.0
 no shutdown
interface s0/1/0
 ip address 172.16.0.2 255.255.255.252
 clock rate 2000000
 no shutdown
end
```
```
enable
configure terminal
hostname BTV-Router
interface fa0/0
 ip address 172.16.10.1 255.255.255.0
 no shutdown
interface s0/1/0
 ip address 172.16.0.1 255.255.255.252
 no shutdown
end
ping 172.16.0.2
```
```
enable
configure terminal
hostname BTV-Dist-SW
vlan 5
 name Users
vlan 6
 name DataCenter
vlan 10
 name Core
exit
interface fa0/1
 switchport mode access
 switchport access vlan 10
interface fa0/2
 switchport mode access
 switchport access vlan 5
interface fa0/6
 switchport mode access
 switchport access vlan 6
exit
interface vlan 5
 ip address 172.16.5.1 255.255.255.0
 no shutdown
interface vlan 6
 ip address 172.16.6.1 255.255.255.0
 no shutdown
interface vlan 10
 ip address 172.16.10.2 255.255.255.0
 no shutdown
end
```