
![image](https://github.com/user-attachments/assets/da5c8ae0-71e0-4b4d-87d9-39dfd6c67c22)


**In your capture, what are the destination IP addresses, ports and protocols for DNS traffic?**

IP 10.0.5.6 for DNS, Dst Port: 50816, UDP protocol is used
if you want to include the replies then 10.0.5.150 is the wks along with port 53

**Perform some basic research.  Does DNS ever use a protocol different than the one found in Deliverable 1?  If so, why?**

Yes it can also use TPC protocols, it uses TPC when the packet size is too large for UPD or it wants to send it more reliably rather than using the faster UPD.

**Figure out how to create a display filter showing only DNS traffic, provide a screenshot that shows at least six DNS packets.**

![image](https://github.com/user-attachments/assets/275dd66d-3b82-4172-84ef-88eb6393b228)


**For use case 1, what are the authoritative name servers for the .edu top level domain?**

a.edu-servers.net.

**For use case 1, Provide a screenshot that shows the reply code from your .edu lookup (note this will be part of the flags field)**

![image](https://github.com/user-attachments/assets/c43dad39-707f-4f2c-82ef-8f844ab8307c)


**For use case 2, provide a screenshot showing the Answer's section of the DNS response for the fw01-yourname query.**

![image](https://github.com/user-attachments/assets/70887a4b-7921-4b8c-80c3-5cb4b9e07b85)


**For use case 3, what server responds to the dns request for champlain.edu, & is it authoritative?**

It is not authoritative. 

**What are the different types of DNS Records?  Provide a brief description of each in your own words. There are dozens of DNS record types, so discuss the more common ones (< 10 of them) but more than (CNAME,A,PTR) discussed in class.**

A Record - Maps a domain name to an IPv4 address
AAAA Record - Maps a domain name to an IPv6 address
CNAME Record - Creates an alias from one domain name to another
MX Record - Specifies mail servers responsible for accepting email for a domain
TXT Record - Stores text information associated with a domain
NS Record - Delegates a DNS zone to use the given authoritative name servers
SOA Record - Start of Authority record
SRV Record - Specifies location of services
PTR Record - Reverse of an A record,

