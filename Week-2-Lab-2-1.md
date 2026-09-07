| VLAN | VLAN_NAME | Hosts Needed | Network | Netmask | Router Address |
|------|-------------|--------------|----------------|-----------------|----------------|
| 1 | Management | 250 | 10.2.14.0/24 | 255.255.255.0 | 10.2.14.1 |
| 100 | FacStaff | 200 | 10.2.15.0/24 | 255.255.255.0 | 10.2.15.1 |
| 110 | Student | 450 | 10.2.12.0/23 | 255.255.254.0 | 10.2.12.1 |
| 130 | StuLab1 | 35 | 10.2.16.128/26 | 255.255.255.192 | 10.2.16.129 |
| 140 | StuLab2 | 65 | 10.2.16.0/25 | 255.255.255.128 | 10.2.16.1 |
| 200 | StuWireless | 1024 | 10.2.0.0/21 | 255.255.248.0 | 10.2.0.1 |
| 210 | FSWireless | 650 | 10.2.8.0/22 | 255.255.252.0 | 10.2.8.1 |

1. 200 StuWireless /21 (2048)	2046	10.2.0.0 to 10.2.7.255
1. 210 FSWireless /22 (1024)	1022	10.2.8.0 to 10.2.11.255
1. 110 Student	/23 (512)	510	10.2.12.0 to 10.2.13.255
1. 1 Management	/24 (256)	254	10.2.14.0 to 10.2.14.255
1. 100 FacStaff	/24 (256)	254	10.2.15.0 to 10.2.15.255
1. 140 StuLab2	/25 (128)	126	10.2.16.0 to 10.2.16.127
1. 130 StuLab1	/26 (64)	62	10.2.16.128 to 10.2.16.191


Useful commands for Lab:

```
(config)interface range FastEthernet 0/x-y (let's you configure multiple ports at one time)
(config-if-range)switchport access vlan x (defines the vlan for all ports in the range)

(config)ip routing (turns on routing on multilayer switches)
(config)interface vlan 100 (brings you into vlan interface config mode)
(config-if)ip address 10.25.100.1 255.255.255.0 (set the ip address of 10.25.100.1 for vlan 100 on a routing switch)

```

Trunk Settings: 

East1: 100,110

East2: 100,110,130

West1: 100,110

West2: 100,110,140


East Core: 100,110,130, 140

West Core: 100,110,130, 140





