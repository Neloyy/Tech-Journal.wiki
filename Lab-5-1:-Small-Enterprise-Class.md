| VLAN | Name | Needed | Network | Subnet Mask | Usable Host Range | Default Gateway | DHCP Pool Range |
|------|------|--------|---------|-------------|-------------------|-----------------|-----------------|
| 10 | Clinic | 300 | 10.20.0.0/23 | 255.255.254.0 | 10.20.0.1 - 10.20.1.254 | 10.20.0.1 | 10.20.0.11 - 10.20.1.254 |
| 20 | Visitor | 300 | 10.20.2.0/23 | 255.255.254.0 | 10.20.2.1 - 10.20.3.254 | 10.20.2.1 | 10.20.2.11 - 10.20.3.254 |
| 30 | Office | 300 | 10.20.4.0/23 | 255.255.254.0 | 10.20.4.1 - 10.20.5.254 | 10.20.4.1 | 10.20.4.11 - 10.20.5.254 |
| 40 | Counseling | 150 | 10.20.6.0/24 | 255.255.255.0 | 10.20.6.1 - 10.20.6.254 | 10.20.6.1 | 10.20.6.11 - 10.20.6.254 |
| 1 | Default (Services) | 150 | 10.20.7.0/24 | 255.255.255.0 | 10.20.7.1 - 10.20.7.254 | 10.20.7.1 | 10.20.7.51 - 10.20.7.254 |

<img width="1427" height="665" alt="image" src="https://github.com/user-attachments/assets/680be389-4e59-416a-9889-58ac87af6eb1" />

<img width="683" height="667" alt="image" src="https://github.com/user-attachments/assets/ae18cf24-51cf-47c2-98ce-1c3672178dff" />

<img width="1005" height="183" alt="image" src="https://github.com/user-attachments/assets/50856d62-ace7-44bd-acb3-c1887f9f1bd9" />

<img width="790" height="590" alt="image" src="https://github.com/user-attachments/assets/117d1e3b-fc8a-47cd-8acb-52c615744bc4" />



Commands used:

```

enable
configure terminal
hostname Hospital-Router
no ip domain-lookup
ip routing
vlan 10
 name Clinic
vlan 20
 name Visitor
vlan 30
 name Office
vlan 40
 name Counseling
exit
interface vlan 1
 description Default-Services
 ip address 10.20.7.1 255.255.255.0
 no shutdown
interface vlan 10
 description Clinic
 ip address 10.20.0.1 255.255.254.0
 no shutdown
interface vlan 20
 description Visitor
 ip address 10.20.2.1 255.255.254.0
 no shutdown
interface vlan 30
 description Office
 ip address 10.20.4.1 255.255.254.0
 no shutdown
interface vlan 40
 description Counseling
 ip address 10.20.6.1 255.255.255.0
 no shutdown
interface range gigabitEthernet1/0/1 - 2
 description Trunks to North-Core and South-Core
 switchport mode trunk
 no shutdown
interface gigabitEthernet1/0/3
 description Link to Data-Center-Core
 switchport mode access
 switchport access vlan 1
 no shutdown
end
write memory

```
North-core:

```
enable
configure terminal
hostname North-Core
no ip domain-lookup
vlan 10
 name Clinic
vlan 20
 name Visitor
vlan 30
 name Office
vlan 40
 name Counseling
exit
interface range gigabitEthernet0/1 - 2
 description Gi0/1 to Router, Gi0/2 to North-Wing-Edge
 switchport mode trunk
end
write memory
```

South-Core:

```
enable
configure terminal
hostname South-Core
no ip domain-lookup
vlan 10
 name Clinic
vlan 20
 name Visitor
vlan 30
 name Office
vlan 40
 name Counseling
exit
interface range gigabitEthernet0/1 - 2
 description Gi0/1 to Router, Gi0/2 to South-Wing-Edge
 switchport mode trunk
interface fastEthernet0/24
 description Trunk to Counseling-Edge
 switchport mode trunk
end
write memory
```

Counsel-edge

```
enable
configure terminal
hostname Counseling-Edge
no ip domain-lookup
vlan 40
 name Counseling
exit
interface range fastEthernet0/1 - 10
 description Counseling
 switchport mode access
 switchport access vlan 40
 spanning-tree portfast
interface gigabitEthernet0/1
 description Trunk to South-Core
 switchport mode trunk
end
write memory
```

North-edge
```
enable
configure terminal
hostname North-Wing-Edge
no ip domain-lookup
vlan 10
 name Clinic
vlan 20
 name Visitor
vlan 30
 name Office
exit
interface range fastEthernet0/1 - 6
 description Clinic
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
interface range fastEthernet0/7 - 10
 description Visitor
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
interface range fastEthernet0/11 - 16
 description Office
 switchport mode access
 switchport access vlan 30
 spanning-tree portfast
interface gigabitEthernet0/1
 description Trunk to North-Core
 switchport mode trunk
end
write memory
```

Data-center:

```
enable
configure terminal
hostname Data-Center-Core
no ip domain-lookup
interface gigabitEthernet0/1
 description Link to Hospital-Router
 switchport mode access
interface range fastEthernet0/1 - 2
 description Servers
 switchport mode access
 spanning-tree portfast
end
write memory
```

```
enable
configure terminal
interface vlan 10
 ip helper-address 10.20.7.2
interface vlan 20
 ip helper-address 10.20.7.2
interface vlan 30
 ip helper-address 10.20.7.2
interface vlan 40
 ip helper-address 10.20.7.2
end
write memory
```