enable passwd: cisco

Commands used:
```

R3# configure terminal
R3(config)# ip access-list standard STND-1
R3(config-std-nacl)# deny 192.168.11.0 0.0.0.255
R3(config-std-nacl)# permit any
R3(config-std-nacl)# exit
R3(config)# interface serial0/0/0
R3(config-if)# ip access-group STND-1 in
R3(config-if)# end
R3# copy running-config startup-config

```

```
R2# configure terminal
R2(config)# ip access-list extended EXTEND-1
R2(config-ext-nacl)# deny ip 192.168.10.0 0.0.0.255 host 200.200.200.1
R2(config-ext-nacl)# permit ip any any
R2(config-ext-nacl)# exit
R2(config)# interface serial0/0/0
R2(config-if)# ip access-group EXTEND-1 out
R2(config-if)# end
R2# copy running-config startup-config
```

```
R1# configure terminal
R1(config)# ip access-list extended BONUS-SERVERS
! Bonus A: ISP cannot reach File Server
R1(config-ext-nacl)# deny ip 200.200.200.0 0.0.0.255 host 192.168.20.210
! Bonus B: Mail Server, SMTP only
R1(config-ext-nacl)# permit tcp any host 192.168.20.200 eq 25
R1(config-ext-nacl)# deny ip any host 192.168.20.200
! Bonus C: Web Server, HTTP only
R1(config-ext-nacl)# permit tcp any host 192.168.20.201 eq 80
R1(config-ext-nacl)# deny ip any host 192.168.20.201
! everything else allowed
R1(config-ext-nacl)# permit ip any any
R1(config-ext-nacl)# exit
R1(config)# interface fastethernet0/0
R1(config-if)# ip access-group BONUS-SERVERS out
R1(config-if)# end
R1# copy running-config startup-config
```
