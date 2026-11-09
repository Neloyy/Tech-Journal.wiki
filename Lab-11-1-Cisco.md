enable passwd: cisco

Screen shots:
<img width="1278" height="703" alt="{9C7DDE19-E1BC-4255-88F0-FA8B970F6C4E}" src="https://github.com/user-attachments/assets/8d68720e-43d1-4110-9922-b4564de5b210" />

<img width="685" height="597" alt="{62E1080C-24E7-43B8-9FDB-31B5C9B0D159}" src="https://github.com/user-attachments/assets/eb84dace-e701-427b-8ddc-e4106a724acf" />
<img width="630" height="354" alt="{1EA8EB7A-E457-4195-BB7F-7AC3C43538A3}" src="https://github.com/user-attachments/assets/f2d6d531-8f8b-47b8-a81f-2f2e0c8ae206" />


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
R1(config-ext-nacl)# deny ip 200.200.200.0 0.0.0.255 host 192.168.20.210
R1(config-ext-nacl)# permit tcp any host 192.168.20.200 eq 25
R1(config-ext-nacl)# deny ip any host 192.168.20.200
R1(config-ext-nacl)# permit tcp any host 192.168.20.201 eq 80
R1(config-ext-nacl)# deny ip any host 192.168.20.201
R1(config-ext-nacl)# permit ip any any
R1(config-ext-nacl)# exit
R1(config)# interface fastethernet0/0
R1(config-if)# ip access-group BONUS-SERVERS out
R1(config-if)# end
R1# copy running-config startup-config
```
