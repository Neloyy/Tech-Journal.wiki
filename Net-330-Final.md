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

## Whats working:

## What's Working

### Edge Switch VLANs and Trunks

`show vlan brief` and `show interfaces trunk` on Main-West-Edge, Main-Central-Edge, Main-DC-Edge and Main-East-Edge.

- Each edge switch has its building's VLANs created and named, with a block of access ports assigned to each VLAN.
- Fa0/1 trunks to the building's distribution switch over 802.1Q and allows only that building's VLANs.

### Distribution Switch Interfaces

`show ip interface brief` on Main-Central-DSW, Main-East-DSW and Main-West-DSW.

- The uplink trunk to the core (Fa0/1) and the downlink trunks to the edge switches are up/up.
- Main-Central-DSW gateways are up/up: Clinic 172.16.0.1, Guest 172.16.4.1, Building Control 172.16.8.1, Production 172.16.13.1, Development 172.16.14.1, Health Records 172.16.15.1.
- Main-East-DSW's Psych gateway (172.16.11.1) and Main-West-DSW's Counseling gateway (172.16.12.1) are up/up.
- Each distribution switch's Backbone VLAN 99 interface (172.16.10.1, .2 and .3) is up/up.

### OSPF Neighbors

`show ip ospf neighbor` on Main-Central-DSW.

- Main-Central-DSW has all three OSPF neighbors on VLAN 99: Main-East-DSW (2.2.2.2), Main-West-DSW (3.3.3.3) and Main-Border (4.4.4.4).
- It is FULL with the DR and BDR. It shows 2WAY with Main-Border because both are DROTHERs, and DROTHERs only form full adjacencies with the DR and BDR. This is normal OSPF behavior on a shared segment.

### OSPF Authentication

`show ip ospf interface vlan 99` on a distribution switch.

- MD5 message digest authentication is enabled on the backbone interface with key ID 1. Neighbors only form adjacencies when their keys match.

### Routing Tables

`show ip route` on Main-Border and Main-East-DSW.

- Main-Border learns every internal subnet through OSPF from the distribution switch that owns it: Psych via Main-East-DSW (172.16.10.2), Counseling via Main-West-DSW (172.16.10.3), and Clinic, Guest, Building Control and the Data Center VLANs via Main-Central-DSW (172.16.10.1).
- Main-Border has a static default route to the ISP (152.16.10.254) and shares it into OSPF. Main-East-DSW shows it as `O*E2 0.0.0.0/0` via 172.16.10.254.

### Pings Between VLANs

- Psych East (172.16.11.10) to Counseling West (172.16.12.10): routed from Main-East-DSW to Main-West-DSW over OSPF.
- Psych East to Production (172.16.13.10): routed from Main-East-DSW to Main-Central-DSW over OSPF.
- Counseling West to Clinic Central (172.16.0.10): routed from Main-West-DSW to Main-Central-DSW over OSPF.
- Clinic West (172.16.0.11) to Clinic Central (172.16.0.10): the Clinic VLAN trunked between buildings, with no routing needed.
- Clinic West to Production (172.16.13.10): inter-VLAN routing on Main-Central-DSW.

### Issues Found and Fixed

- Psych East could not ping its gateway because Main-East-Edge had not been configured, which left the Psych port in VLAN 1. Applying the edge switch config moved Fa0/2 into VLAN 40, and pings then succeeded.

## What's Not Working

- Workstations cannot ping the ISP router (152.16.10.254). Main-Border forwards the traffic, but the ISP has no route back to the private 172.16.0.0/16 addresses and NAT is not configured yet. This is planned for Part 2.
- North and South Community Hospitals are placed in the topology and addressed in the subnet table but not configured yet. This is Part 2.

<img width="660" height="442" alt="image" src="https://github.com/user-attachments/assets/b7e1c62c-c20f-406c-9b55-914239df7cac" />

<img width="698" height="458" alt="image" src="https://github.com/user-attachments/assets/a85ec772-2d62-470e-a1ff-f2db635ab503" />

<img width="683" height="447" alt="image" src="https://github.com/user-attachments/assets/dfc73bc7-7dfe-4daf-9a10-7c422f08a346" />

<img width="725" height="605" alt="image" src="https://github.com/user-attachments/assets/01b3dbdd-7c11-4724-a7ca-053ba5405e32" />

<img width="719" height="643" alt="image" src="https://github.com/user-attachments/assets/4243ca63-285d-40f9-88e8-e5a735d09ab1" />

<img width="683" height="216" alt="image" src="https://github.com/user-attachments/assets/e45a3781-fb5d-4d1f-95cb-76cd783dedb9" />

<img width="673" height="544" alt="image" src="https://github.com/user-attachments/assets/412a4000-e1f6-409e-8913-a82e32a58710" />

<img width="701" height="412" alt="image" src="https://github.com/user-attachments/assets/898ad55c-2e75-471a-a690-bff29fb4fbc3" />

<img width="477" height="256" alt="image" src="https://github.com/user-attachments/assets/6d1307fe-bf9a-40d8-9288-1f20ac8b0f70" />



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

```
enable
configure terminal
interface Vlan99
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 HospOSPF
exit
router ospf 1
 router-id 1.1.1.1
 network 172.16.0.0 0.0.3.255 area 0
 network 172.16.4.0 0.0.3.255 area 0
 network 172.16.8.0 0.0.1.255 area 0
 network 172.16.10.0 0.0.0.255 area 0
 network 172.16.13.0 0.0.0.255 area 0
 network 172.16.14.0 0.0.0.255 area 0
 network 172.16.15.0 0.0.0.255 area 0
 passive-interface Vlan10
 passive-interface Vlan20
 passive-interface Vlan30
 passive-interface Vlan60
 passive-interface Vlan70
 passive-interface Vlan80
end
write memory
```
```
enable
configure terminal
interface Vlan99
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 HospOSPF
exit
router ospf 1
 router-id 2.2.2.2
 network 172.16.10.0 0.0.0.255 area 0
 network 172.16.11.0 0.0.0.255 area 0
 passive-interface Vlan40
end
write memory
```

```
enable
configure terminal
interface Vlan99
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 HospOSPF
exit
router ospf 1
 router-id 3.3.3.3
 network 172.16.10.0 0.0.0.255 area 0
 network 172.16.12.0 0.0.0.255 area 0
 passive-interface Vlan50
end
write memory
```

```
enable
configure terminal
interface GigabitEthernet0/0
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 HospOSPF
exit
router ospf 1
 router-id 4.4.4.4
 network 172.16.10.0 0.0.0.255 area 0
 default-information originate
end
write memory
```