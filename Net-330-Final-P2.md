


Commands run:

```
enable
configure terminal
hostname North-DSW
ip routing
vtp mode transparent
vlan 210
 name North-Clinic
vlan 220
 name North-Guest
vlan 230
 name North-BuildingControl
exit
interface FastEthernet0/24
 description To ISP G0/2 in VLAN 1
 switchport mode access
 switchport access vlan 1
interface FastEthernet0/1
 description Trunk to North-Edge Fa0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 210,220,230
interface Vlan1
 description Public link to ISP
 ip address 89.25.202.1 255.255.255.0
 no shutdown
interface Vlan210
 description North-Clinic gateway
 ip address 172.16.20.1 255.255.255.0
 no shutdown
interface Vlan220
 description North-Guest gateway
 ip address 172.16.21.1 255.255.255.0
 ip helper-address 172.16.20.2
 no shutdown
interface Vlan230
 description North-BuildingControl gateway
 ip address 172.16.22.1 255.255.255.0
 no shutdown
exit
ip route 0.0.0.0 0.0.0.0 89.25.202.254
end
write memory
```

```
enable
configure terminal
hostname North-Edge
vtp mode transparent
vlan 210
 name North-Clinic
vlan 220
 name North-Guest
vlan 230
 name North-BuildingControl
exit
interface FastEthernet0/1
 description Trunk to North-DSW Fa0/1
 switchport mode trunk
 switchport trunk allowed vlan 210,220,230
interface range FastEthernet0/2 - 8
 description North-Clinic (server on Fa0/2, PC on Fa0/3)
 switchport mode access
 switchport access vlan 210
 spanning-tree portfast
interface range FastEthernet0/9 - 12
 description North-Guest (PC on Fa0/9)
 switchport mode access
 switchport access vlan 220
 spanning-tree portfast
interface range FastEthernet0/13 - 16
 description North-BuildingControl
 switchport mode access
 switchport access vlan 230
 spanning-tree portfast
end
write memory
```