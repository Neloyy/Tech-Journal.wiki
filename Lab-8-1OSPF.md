## Security Risk of OSPF
The biggest security flaw I found was that OSPF will trust any device that sends a hello its way. OSPF Hello's are multicast to 224.0.0.5 which means that anyone plugged into a segment that runs OSPF can capture those packets and learn the area, subnet and timer values needed to join. A bad actor can use their own device to spoof a router and form a full adjacency with the actual routers on the network. Once that router has joined and become a neighbor it can inject its own LSAs and pull traffic its way. Then it could be used as a MIM or just as a black hole to sink everything. 



## How OSPF works
OSPF authentication works by making every router prove its identity with a shared secret before packets are accepted. The type of authentication and data are all carried in the OSPF header of every packet, which includes the Hello, DBD, LSR, LSU, and LSAck. Any packet that does not match all those things is thrown out and the two routers wont become neighbors. There are three types of OSPF, type 0, type 1 and type 2. Type 0 is empty and is the default it checks nothing. Type 1 is a simple plain text password of up to 8 characters. It stops accidental joins but if someone is capturing the network traffic they will be able to see everything. Type 2 is the best, its cryptographic and is the one that should be used in practice. The sending router runs the packet along with the shared key through a hash, it uses the public and private key system. So that way even if someone is capturing the packet they cannot get the key. MD5 is the original type 2 algorithm and is still the most common on older gear. 


| Router | Hostname | Interfaces authenticated | Connects to |
|---|---|---|---|
| Router 1 | Jake-BorderRouter1 | G0/0 | Router 3 (10.2.1.0/29) |
| Router 2 | Jake-EastRouter2 | G0/0, G0/1 | Router 3 (10.2.1.20/30), East LAN (10.2.20.0/24) |
| Router 3 | Jake-DataCenterRouter3 | G0/0, G0/1, G0/2 | Router 2 on G0/0, Router 4 on G0/1, Router 1 on G0/2 |
| Router 4 | Jake-WestRouter4 | G0/0, G0/1 | Router 3 (10.2.1.32/30), West LAN (10.2.40.0/24) |

### Router 1
```
enable
configure terminal
interface GigabitEthernet0/0
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 NET330Jake
 end
copy running-config startup-config
```
### Router 2
```
enable
configure terminal
interface GigabitEthernet0/0
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 NET330Jake
 exit
interface GigabitEthernet0/1
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 NET330Jake
 end
copy running-config startup-config
```

### Router 3
```
enable
configure terminal
interface GigabitEthernet0/0
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 NET330Jake
 exit
interface GigabitEthernet0/1
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 NET330Jake
 exit
interface GigabitEthernet0/2
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 NET330Jake
 end
copy running-config startup-config
```

### Router 4
```
enable
configure terminal
interface GigabitEthernet0/0
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 NET330Jake
 exit
interface GigabitEthernet0/1
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 NET330Jake
 end
copy running-config startup-config
```


References
• [RFC 2328: OSPF Version 2 (Appendix D, Authentication)](https://www.rfc-editor.org/rfc/rfc2328)
• [RFC 5709: OSPFv2 HMAC-SHA Cryptographic Authentication](https://www.rfc-editor.org/rfc/rfc5709)
• [IANA: OSPF Authentication Codes](https://www.iana.org/assignments/ospf-authentication-codes/ospf-authentication-codes.xhtml)
• [Cisco: Configure OSPF Authentication](https://www.cisco.com/c/en/us/support/docs/ip/open-shortest-path-first-ospf/13697-25.html)
• [Cisco: OSPFv2 Cryptographic Authentication](https://cisco.com/en/US/docs/ios-xml/ios/iproute_ospf/configuration/xe-3s/iro-ospfv2-crypto-authen-xe.html)
• [NetworkLessons: OSPF HMAC-SHA Extended Authentication](https://networklessons.com/ospf/ospf-sha-hmac-extended-authentication/)