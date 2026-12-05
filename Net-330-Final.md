# Subnet Table

## Main Campus

| VLAN ID | VLAN Name | Network Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| 10 | Clinic | 172.16.0.0 | 255.255.252.0 | 172.16.0.1 |
| 20 | Guest | 172.16.4.0 | 255.255.252.0 | 172.16.4.1 |
| 30 | BuildingControl | 172.16.8.0 | 255.255.254.0 | 172.16.8.1 |
| 40 | Psych | 172.16.11.0 | 255.255.255.0 | 172.16.11.1 |
| 50 | Counseling | 172.16.12.0 | 255.255.255.0 | 172.16.12.1 |
| 60 | Production | 172.16.13.0 | 255.255.255.0 | 172.16.13.1 |
| 70 | Development | 172.16.14.0 | 255.255.255.0 | 172.16.14.1 |
| 80 | HealthRecords | 172.16.15.0 | 255.255.255.0 | 172.16.15.1 |
| 99 | Backbone | 172.16.10.0 | 255.255.255.0 | N/A |

## South Community Hospital

| VLAN ID | VLAN Name | Network Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| 110 | South-Clinic | 172.16.16.0 | 255.255.255.0 | 172.16.16.1 |
| 120 | South-Guest | 172.16.17.0 | 255.255.255.0 | 172.16.17.1 |
| 130 | South-BuildingControl | 172.16.18.0 | 255.255.255.0 | 172.16.18.1 |

## North Community Hospital

| VLAN ID | VLAN Name | Network Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| 210 | North-Clinic | 172.16.20.0 | 255.255.255.0 | 172.16.20.1 |
| 220 | North-Guest | 172.16.21.0 | 255.255.255.0 | 172.16.21.1 |
| 230 | North-BuildingControl | 172.16.22.0 | 255.255.255.0 | 172.16.22.1 |


## Commands Used:

```
enable
configure terminal
hostname Main-Core
vtp mode transparent
vlan 10
 name Clinic
vlan 20
 name Guest
vlan 30
 name BuildingControl
vlan 99
 name Backbone
exit
interface FastEthernet0/1
 description To Main-Border G0/0
 switchport mode access
 switchport access vlan 99
 spanning-tree portfast
interface range FastEthernet0/2 - 4
 description Trunks to West, Central, East DSWs
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,99
end
write memory
```
```
enable
configure terminal
hostname Main-Central-DSW
ip routing
vtp mode transparent
vlan 10
 name Clinic
vlan 20
 name Guest
vlan 30
 name BuildingControl
vlan 60
 name Production
vlan 70
 name Development
vlan 80
 name HealthRecords
vlan 99
 name Backbone
exit
interface FastEthernet0/1
 description Trunk to Main-Core Fa0/3
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,99
interface FastEthernet0/2
 description Trunk to Main-Central-Edge Fa0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
interface FastEthernet0/3
 description Trunk to Main-DC-Edge Fa0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 60,70,80
interface Vlan10
 description Clinic gateway
 ip address 172.16.0.1 255.255.252.0
 no shutdown
interface Vlan20
 description Guest gateway
 ip address 172.16.4.1 255.255.252.0
 no shutdown
interface Vlan30
 description Building Control gateway
 ip address 172.16.8.1 255.255.254.0
 no shutdown
interface Vlan60
 description Production gateway
 ip address 172.16.13.1 255.255.255.0
 no shutdown
interface Vlan70
 description Development gateway
 ip address 172.16.14.1 255.255.255.0
 no shutdown
interface Vlan80
 description Health Records gateway
 ip address 172.16.15.1 255.255.255.0
 no shutdown
interface Vlan99
 description Backbone
 ip address 172.16.10.1 255.255.255.0
 no shutdown
end
write memory
```
```
enable
configure terminal
hostname Main-East-DSW
ip routing
vtp mode transparent
vlan 10
 name Clinic
vlan 20
 name Guest
vlan 30
 name BuildingControl
vlan 40
 name Psych
vlan 99
 name Backbone
exit
interface FastEthernet0/1
 description Trunk to Main-Core Fa0/4
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,99
interface FastEthernet0/2
 description Trunk to Main-East-Edge Fa0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40
interface Vlan40
 description Psych gateway
 ip address 172.16.11.1 255.255.255.0
 no shutdown
interface Vlan99
 description Backbone
 ip address 172.16.10.2 255.255.255.0
 no shutdown
end
write memory
```
West same as east with some name changes.

Main Edges:

```
enable
configure terminal
hostname Main-West-Edge
vtp mode transparent
vlan 10
 name Clinic
vlan 20
 name Guest
vlan 30
 name BuildingControl
vlan 50
 name Counseling
exit
interface FastEthernet0/1
 description Trunk to Main-West-DSW Fa0/2
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,50
interface FastEthernet0/2
 description Counseling West PC
 switchport mode access
 switchport access vlan 50
 spanning-tree portfast
interface range FastEthernet0/3 - 8
 description Clinic
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
interface range FastEthernet0/9 - 12
 description Guest
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
interface range FastEthernet0/13 - 16
 description Building Control
 switchport mode access
 switchport access vlan 30
 spanning-tree portfast
interface range FastEthernet0/17 - 20
 description Counseling
 switchport mode access
 switchport access vlan 50
 spanning-tree portfast
end
write memory
```

```
enable
configure terminal
hostname Main-Central-Edge
vtp mode transparent
vlan 10
 name Clinic
vlan 20
 name Guest
vlan 30
 name BuildingControl
exit
interface FastEthernet0/1
 description Trunk to Main-Central-DSW Fa0/2
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
interface range FastEthernet0/2 - 8
 description Clinic
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
interface range FastEthernet0/9 - 12
 description Guest
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
interface range FastEthernet0/13 - 16
 description Building Control
 switchport mode access
 switchport access vlan 30
 spanning-tree portfast
end
write memory
```

```
enable
configure terminal
hostname Main-DC-Edge
vtp mode transparent
vlan 60
 name Production
vlan 70
 name Development
vlan 80
 name HealthRecords
exit
interface FastEthernet0/1
 description Trunk to Main-Central-DSW Fa0/3
 switchport mode trunk
 switchport trunk allowed vlan 60,70,80
interface range FastEthernet0/2 - 8
 description Production servers
 switchport mode access
 switchport access vlan 60
 spanning-tree portfast
interface range FastEthernet0/9 - 12
 description Development servers
 switchport mode access
 switchport access vlan 70
 spanning-tree portfast
interface range FastEthernet0/13 - 16
 description Health Record servers
 switchport mode access
 switchport access vlan 80
 spanning-tree portfast
end
write memory
```

```
enable
configure terminal
hostname Main-East-Edge
vtp mode transparent
vlan 10
 name Clinic
vlan 20
 name Guest
vlan 30
 name BuildingControl
vlan 40
 name Psych
exit
interface FastEthernet0/1
 description Trunk to Main-East-DSW Fa0/2
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40
interface range FastEthernet0/2 - 8
 description Psych
 switchport mode access
 switchport access vlan 40
 spanning-tree portfast
interface range FastEthernet0/9 - 12
 description Clinic
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
interface range FastEthernet0/13 - 16
 description Guest
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
interface range FastEthernet0/17 - 20
 description Building Control
 switchport mode access
 switchport access vlan 30
 spanning-tree portfast
end
write memory
```

```
enable
configure terminal
hostname ISP
interface GigabitEthernet0/0
 description To Main-Border G0/1
 ip address 152.16.10.254 255.255.255.0
 no shutdown
interface GigabitEthernet0/1
 description To South
 ip address 212.232.16.254 255.255.255.0
 no shutdown
interface GigabitEthernet0/2
 description To North
 ip address 89.25.202.254 255.255.255.0
 no shutdown
end
write memory
```

```
enable
configure terminal
hostname Main-Border
interface GigabitEthernet0/0
 description Backbone VLAN 99 via Main-Core Fa0/1
 ip address 172.16.10.254 255.255.255.0
 no shutdown
interface GigabitEthernet0/1
 description To ISP G0/0
 ip address 152.16.10.1 255.255.255.0
 no shutdown
exit
ip route 0.0.0.0 0.0.0.0 152.16.10.254
end
write memory
```