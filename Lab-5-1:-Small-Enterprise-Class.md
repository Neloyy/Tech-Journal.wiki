| VLAN | Name | Needed | Network | Subnet Mask | Usable Host Range | Default Gateway | DHCP Pool Range |
|------|------|--------|---------|-------------|-------------------|-----------------|-----------------|
| 10 | Clinic | 300 | 10.20.0.0/23 | 255.255.254.0 | 10.20.0.1 - 10.20.1.254 | 10.20.0.1 | 10.20.0.11 - 10.20.1.254 |
| 20 | Visitor | 300 | 10.20.2.0/23 | 255.255.254.0 | 10.20.2.1 - 10.20.3.254 | 10.20.2.1 | 10.20.2.11 - 10.20.3.254 |
| 30 | Office | 300 | 10.20.4.0/23 | 255.255.254.0 | 10.20.4.1 - 10.20.5.254 | 10.20.4.1 | 10.20.4.11 - 10.20.5.254 |
| 40 | Counseling | 150 | 10.20.6.0/24 | 255.255.255.0 | 10.20.6.1 - 10.20.6.254 | 10.20.6.1 | 10.20.6.11 - 10.20.6.254 |
| 1 | Default (Services) | 150 | 10.20.7.0/24 | 255.255.255.0 | 10.20.7.1 - 10.20.7.254 | 10.20.7.1 | 10.20.7.51 - 10.20.7.254 |

<img width="1427" height="665" alt="image" src="https://github.com/user-attachments/assets/680be389-4e59-416a-9889-58ac87af6eb1" />

<img width="683" height="667" alt="image" src="https://github.com/user-attachments/assets/ae18cf24-51cf-47c2-98ce-1c3672178dff" />

<img width="1005" height="183" alt="image" src="https://github.com/user-attachments/assets/50856d62-ace7-44bd-acb3-c1887f9f1bd9" />

<img width="790" height="590" alt="image" src="https://github.com/user-attachments/assets/117d1e3b-fc8a-47cd-8acb-52c615744bc4" />



Commands used:

```

enable
configure terminal
hostname Hospital-Router
no ip domain-lookup
ip routing
vlan 10
 name Clinic
vlan 20
 name Visitor
vlan 30
 name Office
vlan 40
 name Counseling
exit
interface vlan 1
 description Default-Services
 ip address 10.20.7.1 255.255.255.0
 no shutdown
interface vlan 10
 description Clinic
 ip address 10.20.0.1 255.255.254.0
 no shutdown
interface vlan 20
 description Visitor
 ip address 10.20.2.1 255.255.254.0
 no shutdown
interface vlan 30
 description Office
 ip address 10.20.4.1 255.255.254.0
 no shutdown
interface vlan 40
 description Counseling
 ip address 10.20.6.1 255.255.255.0
 no shutdown
interface range gigabitEthernet1/0/1 - 2
 description Trunks to North-Core and South-Core
 switchport mode trunk
 no shutdown
interface gigabitEthernet1/0/3
 description Link to Data-Center-Core
 switchport mode access
 switchport access vlan 1
 no shutdown
end
write memory

```
North-core:

```
enable
configure terminal
hostname North-Core
no ip domain-lookup
vlan 10
 name Clinic
vlan 20
 name Visitor
vlan 30
 name Office
vlan 40
 name Counseling
exit
interface range gigabitEthernet0/1 - 2
 description Gi0/1 to Router, Gi0/2 to North-Wing-Edge
 switchport mode trunk
end
write memory
```

South-Core:

```
enable
configure terminal
hostname South-Core
no ip domain-lookup
vlan 10
 name Clinic
vlan 20
 name Visitor
vlan 30
 name Office
vlan 40
 name Counseling
exit
interface range gigabitEthernet0/1 - 2
 description Gi0/1 to Router, Gi0/2 to South-Wing-Edge
 switchport mode trunk
interface fastEthernet0/24
 description Trunk to Counseling-Edge
 switchport mode trunk
end
write memory
```

Counsel-edge

```
enable
configure terminal
hostname Counseling-Edge
no ip domain-lookup
vlan 40
 name Counseling
exit
interface range fastEthernet0/1 - 10
 description Counseling
 switchport mode access
 switchport access vlan 40
 spanning-tree portfast
interface gigabitEthernet0/1
 description Trunk to South-Core
 switchport mode trunk
end
write memory
```

North-edge
```
enable
configure terminal
hostname North-Wing-Edge
no ip domain-lookup
vlan 10
 name Clinic
vlan 20
 name Visitor
vlan 30
 name Office
exit
interface range fastEthernet0/1 - 6
 description Clinic
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
interface range fastEthernet0/7 - 10
 description Visitor
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
interface range fastEthernet0/11 - 16
 description Office
 switchport mode access
 switchport access vlan 30
 spanning-tree portfast
interface gigabitEthernet0/1
 description Trunk to North-Core
 switchport mode trunk
end
write memory
```

Data-center:

```
enable
configure terminal
hostname Data-Center-Core
no ip domain-lookup
interface gigabitEthernet0/1
 description Link to Hospital-Router
 switchport mode access
interface range fastEthernet0/1 - 2
 description Servers
 switchport mode access
 spanning-tree portfast
end
write memory
```

```
enable
configure terminal
interface vlan 10
 ip helper-address 10.20.7.2
interface vlan 20
 ip helper-address 10.20.7.2
interface vlan 30
 ip helper-address 10.20.7.2
interface vlan 40
 ip helper-address 10.20.7.2
end
write memory
```

Trouble shooting:
## Troubleshooting Log

### 1. "Invalid Start IP address entered" when adding the Clinic DHCP pool
**Symptom:** Adding the Clinic pool (start 10.20.0.11, mask 255.255.254.0, 500 users) on the DHCP server failed with "Invalid Start IP address entered."

**Cause:** Packet Tracer does not allow DHCP pools to overlap. The default serverPool was still on its default settings (10.20.x.x with 512 users), which overlapped the Clinic range.

**Fix:** Edited the serverPool first so it only covers VLAN 1, then clicked **Save**:
- Gateway: 10.20.7.1
- DNS: 10.20.7.3
- Start IP: 10.20.7.51
- Mask: 255.255.255.0
- Max Users: 204

Then re-entered the Clinic pool and clicked **Add**.

---

### 2. North-Clinic PC failed DHCP (APIPA address)
**Symptom:** North-Clinic received 169.254.122.136 with "DHCP failed. APIPA is being used." The link between Hospital-Router and Data-Center-Core had an orange light on the router side that never turned green.

**Troubleshooting:** Checked spanning tree on the router:
```
Hospital-Router> show spanning-tree vlan 1
Interface        Role Sts Cost      Prio.Nbr Type
Gi1/0/2          Root FWD 4         128.2    P2p
Gi1/0/1          Desg FWD 4         128.1    P2p
Gi1/0/3          Desg BKN*4         128.3    P2p *TYPE_Inc
```
Gi1/0/3 was in a broken (BKN) state with a type inconsistency flag. `show interfaces gigabitEthernet1/0/3 switchport` showed the router side was correctly set to static access, so the problem was on the other end of the link.

**Cause:** Type inconsistency. The router's Gi1/0/3 was an access port, but Data-Center-Core's Gi0/1 was configured as a trunk. Spanning tree blocked the port because the two ends disagreed, so DHCP requests never reached the server.

**Fix:** Set Data-Center-Core's Gi0/1 to access and restarted the port:
```
configure terminal
interface gigabitEthernet0/1
 switchport mode access
 shutdown
 no shutdown
end
write memory
```

**Verification:** `show spanning-tree vlan 1` showed Gi1/0/3 as **Desg FWD** with no flag, the link turned green, and North-Clinic received an address from the Clinic pool via DHCP.

---

### 3. Counseling PC failed DHCP while South PCs worked
**Symptom:** The Counseling PC got an APIPA address, while PCs on South-Wing-Edge received DHCP addresses normally.

**Cause:** The Counseling pool's start IP was typed as 10.20.5.11 instead of 10.20.6.11. 10.20.5.11 belongs to the Office subnet (10.20.4.0/23), so the server had no valid addresses for VLAN 40 (10.20.6.0/24).

**Fix:** Corrected the Counseling pool's start IP to 10.20.6.11, clicked **Save**, then renewed the PC by switching it to Static and back to DHCP.

**Verification:** The Counseling PC received a 10.20.6.x address with gateway 10.20.6.1.

---

### Other Notes
- **Portfast warnings:** Enabling `spanning-tree portfast` on the edge access ports printed a warning for every port. This is expected. Portfast only applies to access ports, and these ports only connect to single PCs. The uplink (Gi0/1) does not have portfast, so there is no loop risk.
- **Copied description:** South-Core's config was copied from North-Core, so the Gi0/2 description still said "North-Wing-Edge." Corrected it to "South-Wing-Edge."
- **Spanning tree root:** `show spanning-tree vlan 1` showed the Hospital-Router is not the root bridge (the root is reached through Gi1/0/2 on the South side). This doesn't break anything here, but in a real deployment the core/distribution device should be root, set with `spanning-tree vlan 1,10,20,30,40 root primary`.
