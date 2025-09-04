<button onclick="history.back()">Go Back</button>

Default gateway: 192.168.1.250

Ping request:

Source = 192.168.1.123
Destination = 192.168.1.250

Ping reply:

Source = 192.168.1.250
Destination = 192.168.1.123

workstation NIC = 1c:69:7a:a6:49:2b
Default gate NIC = 0c:59:9c:f7:de:30 or 00:00:5e:00:01:ca(on the request its the one ending in ca and in the reply its the other mac)
<img width="622" height="96" alt="{59432843-C115-42F0-AEEA-037F65E104FB}" src="https://github.com/user-attachments/assets/717fe35d-15a8-427c-9cda-c44cd46cfd4c" />

Part 2:

Request:

Source MAC = 1c:69:7a:a6:49:2b

Destination MAC: 00:00:5e:00:01:ca

What is the MAC address for 34.174.229.22?
It is the MAC of the default gateway because if the IP is outside of the network it returns the default gateway.

Neighbor Ping:

Source MAC =  1c:69:7a:a6:49:2b
Destination MAC = 1c:69:7a:a6:49:0b

 What is the MAC address of your neighbor's PC? If the ping failed. what do you think might be the cause?
The ping failed because of firewall rules set on mine and my neighbor's PC. It is a security risk to be replying to all pings in a network if someone wanted to scan the network for IPs and MAC addresses. 

The type field is what shows what the next layers header is.

<img width="819" height="99" alt="{0179B2BF-58A2-4698-938C-4E08CE0BBD27}" src="https://github.com/user-attachments/assets/210533c7-facb-4043-9831-262b863331f7" />

The Protocol field shows what the next header is.

<img width="568" height="216" alt="{5AB280D9-C697-42BD-9FFB-A720B59139E6}" src="https://github.com/user-attachments/assets/a83df0e4-ba3b-4137-9de6-bc4e48e1b328" />

The first 6 bytes in the packet represent the destination MAC address. 

<img width="570" height="146" alt="{061EA80F-349A-4C73-B172-EF87F4FE9B83}" src="https://github.com/user-attachments/assets/49743814-4539-46c3-b313-bf48d89ef3fe" />

