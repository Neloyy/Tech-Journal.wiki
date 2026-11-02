

commands run:

```
BTV-Router:
configure terminal
interface fa0/1
 ip address 192.168.2.2 255.255.255.252
 no shutdown
end


VT-ISP:
enable
configure terminal
hostname Vermont-ISP
interface fa0/1
 ip address 192.168.2.1 255.255.255.252
 no shutdown
interface fa0/0
 ip address 192.168.1.1 255.255.255.252
 no shutdown
end

Pacific:
enable
configure terminal
hostname Pacific-ISP
interface fa0/0
 ip address 192.168.1.2 255.255.255.252
 no shutdown
interface fa0/1
 ip address 192.168.3.1 255.255.255.252
 no shutdown
interface s0/1/0
 ip address 192.168.4.1 255.255.255.252
 clock rate 2000000
 no shutdown
end


Partner:
enable
configure terminal
hostname Partner-Co
interface fa0/0
 ip address 192.168.3.2 255.255.255.252
 no shutdown
interface fa0/1
 ip address 10.15.6.1 255.255.255.0
 no shutdown
end

Costumer:
enable
configure terminal
hostname Customer-Co
interface s0/1/0
 ip address 192.168.4.2 255.255.255.252
 no shutdown
interface fa0/0
 ip address 10.200.24.1 255.255.255.0
 no shutdown
end

BVT-Router:
configure terminal
ip route 0.0.0.0 0.0.0.0 192.168.2.1
router ospf 1
 default-information originate
exit
router bgp 3033
 neighbor 192.168.2.1 remote-as 1010
 redistribute ospf 1
end


VT-ISP:
configure terminal
router bgp 1010
 neighbor 192.168.2.2 remote-as 3033
 neighbor 192.168.1.2 remote-as 2054
 network 192.168.1.0 mask 255.255.255.252
 network 192.168.2.0 mask 255.255.255.252
end


pacific:
configure terminal
router bgp 2054
 neighbor 192.168.1.1 remote-as 1010
 neighbor 192.168.3.2 remote-as 34908
 neighbor 192.168.4.2 remote-as 5132
 network 192.168.3.0 mask 255.255.255.252
 network 192.168.4.0 mask 255.255.255.252
end


partner:
configure terminal
router bgp 34908
 neighbor 192.168.3.1 remote-as 2054
 network 10.15.6.0 mask 255.255.255.0
end


customer:
configure terminal
router bgp 5132
 neighbor 192.168.4.1 remote-as 2054
 network 10.200.24.0 mask 255.255.255.0
end
```