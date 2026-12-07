
<img width="646" height="143" alt="image" src="https://github.com/user-attachments/assets/97acf080-3f59-413a-8e20-5f41d82982b4" />


Commands used:

Router2:
```
enable
configure terminal
hostname R2
interface FastEthernet0/0
 ip address 20.0.0.1 255.0.0.0
 no shutdown
interface Serial0/0/0
 ip address 30.0.0.2 255.0.0.0
 no shutdown
end
copy running-config startup-config
```


Router1:
```
enable
configure terminal
hostname R1
interface FastEthernet0/0
 ip address 192.168.0.1 255.255.255.0
 no shutdown
interface Serial0/0/0
 ip address 30.0.0.1 255.0.0.0
 clock rate 2000000
 no shutdown
exit
ip route 0.0.0.0 0.0.0.0 30.0.0.2
end
```

Configure pat on r1
```
configure terminal
interface FastEthernet0/0
 ip nat inside
interface Serial0/0/0
 ip nat outside
exit
ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0
access-list 1 permit 192.168.0.0 0.0.0.255
ip nat inside source list 1 pool test overload
end
copy running-config startup-config
```