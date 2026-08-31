connected to router with putty COM4

```
Would you like to enter the initial configuration dialog? [yes/no]: n
Would you like to terminate autoinstall? [yes]: y

Cisco commands:

enable

conf t

interface FastEthernet0/1

ip address 192.168.3.1 255.255.255.0

exit 

interface FastEthernet0/1

ip address 192.168.1.1 255.255.255.0

Kali Commands:

sudo ip addr add 192.168.3.2/24 dev eth0
```

Ran into issue with ping connect: Network Unreachable

Had to set default gateway in setting.