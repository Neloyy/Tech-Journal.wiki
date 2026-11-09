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