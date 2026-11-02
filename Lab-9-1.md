


commands run:

```

enable
configure terminal
hostname MTL-Router
interface fa0/0
 ip address 172.16.20.1 255.255.255.0
 no shutdown
interface s0/1/0
 ip address 172.16.0.2 255.255.255.252
 clock rate 2000000
 no shutdown
end
```