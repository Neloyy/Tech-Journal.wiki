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