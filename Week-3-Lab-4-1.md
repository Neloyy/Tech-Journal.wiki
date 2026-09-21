Commands used

```
ip routing
show ip route

switchport trunk encapsulation dot1q
copy running-config startup-config

```

VLAN Name | VLAN # | Net/Mask | Default Gateway
-- | -- | -- | --
West Clinic | 100 | 192.168.10.0/24 | 192.168.10.1
West Admin | 110 | 192.168.11.0/24 | 192.168.11.1
Central Clinic | 200 | 192.168.20.0/24 | 192.168.20.1
Central Admin | 210 | 192.168.21.0/24 | 192.168.21.1
East Clinic | 300 | 192.168.30.0/24 | 192.168.30.1
East Admin | 310 | 192.168.31.0/24 | 192.168.31.1
Backbone (future) | 50 | 192.168.50.0/24 |  
