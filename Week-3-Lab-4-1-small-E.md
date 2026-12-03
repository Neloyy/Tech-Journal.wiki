
<img width="461" height="241" alt="image" src="https://github.com/user-attachments/assets/d2c51567-aa5c-4deb-982b-dbbdf6b216a3" />


<img width="715" height="316" alt="image" src="https://github.com/user-attachments/assets/2860beaf-1764-4788-a70b-d4d4a5170631" />


## Commands Used:


West-MLS:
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

Central-MLS
```
enable
conf t
hostname Central-MLS
no ip domain-lookup
ip routing
vlan 50
 name Backbone
vlan 200
 name Central-Clinic
vlan 210
 name Central-Admin
exit
interface vlan 200
 ip address 192.168.20.1 255.255.255.0
 no shutdown
interface vlan 210
 ip address 192.168.21.1 255.255.255.0
 no shutdown
interface vlan 50
 ip address 192.168.50.2 255.255.255.0
 no shutdown
interface range gi1/0/1 - 2
 switchport trunk encapsulation dot1q
 switchport mode trunk
interface range gi1/0/23 - 24
 switchport mode access
 switchport access vlan 50
exit
ip route 192.168.10.0 255.255.255.0 192.168.50.1
ip route 192.168.11.0 255.255.255.0 192.168.50.1
ip route 192.168.30.0 255.255.255.0 192.168.50.3
ip route 192.168.31.0 255.255.255.0 192.168.50.3
end
copy run start
```
East-MLS:

```
enable
conf t
hostname East-MLS
no ip domain-lookup
ip routing
vlan 50
 name Backbone
vlan 300
 name East-Clinic
vlan 310
 name East-Admin
exit
interface vlan 300
 ip address 192.168.30.1 255.255.255.0
 no shutdown
interface vlan 310
 ip address 192.168.31.1 255.255.255.0
 no shutdown
interface vlan 50
 ip address 192.168.50.3 255.255.255.0
 no shutdown
interface range gi1/0/1 - 2
 switchport trunk encapsulation dot1q
 switchport mode trunk
interface gi1/0/24
 switchport mode access
 switchport access vlan 50
exit
ip route 192.168.10.0 255.255.255.0 192.168.50.1
ip route 192.168.11.0 255.255.255.0 192.168.50.1
ip route 192.168.20.0 255.255.255.0 192.168.50.2
ip route 192.168.21.0 255.255.255.0 192.168.50.2
end
copy run start
```

Switches:

```
enable
conf t
hostname SWITCH-NAME
no ip domain-lookup
vlan 100
 name West-Clinic
vlan 110
 name West-Admin
exit
interface range fa0/1 - 12
 switchport mode access
 switchport access vlan 100
interface range fa0/13 - 24
 switchport mode access
 switchport access vlan 110
interface gi0/1
 switchport mode trunk
end
copy run start
```
Had to do some trouble shooting, could only ping out of west and not east or central, had to update names of vlan and assigned number