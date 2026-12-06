
<img width="673" height="350" alt="image" src="https://github.com/user-attachments/assets/ea00803c-52bf-4bc4-bd3e-1880d08c61de" />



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

```
enable
configure terminal
hostname South-DSW
ip routing
vtp mode transparent
vlan 110
 name South-Clinic
vlan 120
 name South-Guest
vlan 130
 name South-BuildingControl
exit
interface FastEthernet0/24
 description To ISP G0/1 in VLAN 1
 switchport mode access
 switchport access vlan 1
interface FastEthernet0/1
 description Trunk to South-Edge Fa0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 110,120,130
interface Vlan1
 description Public link to ISP
 ip address 212.232.16.1 255.255.255.0
 no shutdown
interface Vlan110
 description South-Clinic gateway
 ip address 172.16.16.1 255.255.255.0
 no shutdown
interface Vlan120
 description South-Guest gateway
 ip address 172.16.17.1 255.255.255.0
 ip helper-address 172.16.16.2
 no shutdown
interface Vlan130
 description South-BuildingControl gateway
 ip address 172.16.18.1 255.255.255.0
 no shutdown
exit
ip route 0.0.0.0 0.0.0.0 212.232.16.254
end
write memory
```

```
enable
configure terminal
hostname South-Edge
vtp mode transparent
vlan 110
 name South-Clinic
vlan 120
 name South-Guest
vlan 130
 name South-BuildingControl
exit
interface FastEthernet0/1
 description Trunk to South-DSW Fa0/1
 switchport mode trunk
 switchport trunk allowed vlan 110,120,130
interface range FastEthernet0/2 - 8
 description South-Clinic (server on Fa0/2, PC on Fa0/3)
 switchport mode access
 switchport access vlan 110
 spanning-tree portfast
interface range FastEthernet0/9 - 12
 description South-Guest (PC on Fa0/9)
 switchport mode access
 switchport access vlan 120
 spanning-tree portfast
interface range FastEthernet0/13 - 16
 description South-BuildingControl
 switchport mode access
 switchport access vlan 130
 spanning-tree portfast
end
write memory
```

```
enable
configure terminal
interface Vlan10
 ip helper-address 172.16.13.2
interface Vlan20
 ip helper-address 172.16.13.2
interface Vlan30
 ip helper-address 172.16.13.2
interface Vlan70
 ip helper-address 172.16.13.2
interface Vlan80
 ip helper-address 172.16.13.2
end
write memory
```

