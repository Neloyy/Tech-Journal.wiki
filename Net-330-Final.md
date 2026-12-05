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
