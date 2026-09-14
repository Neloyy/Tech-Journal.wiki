Configuring DHCP server:

<img width="683" height="665" alt="{BBF91C29-42D1-4B3F-B4F3-D1CFA3A1050D}" src="https://github.com/user-attachments/assets/6769a7a0-176b-4dc5-93f9-4814dc9ea99a" />

```
interface vlan 100
east-csw-01(config-if)#ip helper-address 10.2.14.2
east-csw-01(config-if)#exit
east-csw-01(config)#interface vlan 110
east-csw-01(config-if)#ip helper-address 10.2.14.2
east-csw-01(config-if)#exit
east-csw-01(config)#interface vlan 130
east-csw-01(config-if)#ip helper-address 10.2.14.2
east-csw-01(config-if)#exit
east-csw-01(config)#interface vlan 140
east-csw-01(config-if)#ip helper-address 10.2.14.2
```

