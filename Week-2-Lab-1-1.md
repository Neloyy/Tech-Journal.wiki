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

![alt](https://mail.google.com/mail/u/0?ui=2&ik=7a4ce3dded&attid=0.1&permmsgid=msg-a:r4804483711856008123&th=1a0591b8967da50d&view=fimg&fur=ip&permmsgid=msg-a:r4804483711856008123&sz=s0-l75-ft&attbid=ANGjdJ_YQG7dR8hAGgFpdySbM03vDuXKs-tlVMFd9OpRrRKj6LTxbJs5UZ0wzSXU9dc1Otd490ZkqzryVXqHzXy2iSP_shpfVPW6jGhktdALD--3KLGBvJp2xh5qvfQ&disp=emb&realattid=ii_1a0591b7ea7f973a3ed1&zw)