## Security Risk of OSPF


## How OSPF works

| Router | Hostname | Interfaces authenticated | Connects to |
|---|---|---|---|
| Router 1 | Jake-BorderRouter1 | G0/0 | Router 3 (10.2.1.0/29) |
| Router 2 | Jake-EastRouter2 | G0/0, G0/1 | Router 3 (10.2.1.20/30), East LAN (10.2.20.0/24) |
| Router 3 | Jake-DataCenterRouter3 | G0/0, G0/1, G0/2 | Router 2 on G0/0, Router 4 on G0/1, Router 1 on G0/2 |
| Router 4 | Jake-WestRouter4 | G0/0, G0/1 | Router 3 (10.2.1.32/30), West LAN (10.2.40.0/24) |