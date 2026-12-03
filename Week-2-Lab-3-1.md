Contents

[Issue 1: DHCP Starvation (Address Pool Exhaustion)](https://github.com/Neloyy/Tech-Journal/wiki/Week-2-Lab-3-1#issue-1-dhcp-starvation-address-pool-exhaustion)
[Issue 2: Rogue DHCP Servers (DHCP Spoofing)](https://github.com/Neloyy/Tech-Journal/wiki/Week-2-Lab-3-1#issue-2-rogue-dhcp-servers-dhcp-spoofing)
[Issue 3: Malicious DHCP Options](https://github.com/Neloyy/Tech-Journal/wiki/Week-2-Lab-3-1#issue-3-malicious-dhcp-options)
[References](https://github.com/Neloyy/Tech-Journal/wiki/Week-2-Lab-3-1#references)
Issue 1: DHCP Starvation (Address Pool Exhaustion)

Vulnerability and exploitation: 

A DHCP server takes addresses from a finite pool and identifies each client solely by the hardware address that the client supplies. It has no way of knowing whether the hardware address is genuine or not. RFC 2131 itself cautions that a malicious client could claim every address in the pool and thus render legitimate clients unable to get an address (Droms, 1997). A starvation attack involves the attacker sending a very large number of DHCPDISCOVER messages to the network, each with a different spoofed MAC address. The server will then allocate an address to each of the fake clients and the pool will be exhausted (SecureW2, n.d.). Tools such as Yersinia and dhcpstarv are freely available to automate this process. A single laptop on a wall jack or Wi-Fi network can be used to starve a network of addresses and thus leave the printers, phones and new users with nothing (SecureW2, n.d.). Starvation is often just a pre-requisite to the actual attack. Once the legitimate server is no longer able to respond, the attacker can then introduce a rogue DHCP server (Issue 2) and become the only server that new clients will be able to talk to (SecureW2, n.d.; MITRE, n.d.).

Defensive measures: 

the primary control is DHCP snooping on the access switches, augmented by per-port rate limiting. The ip dhcp snooping limit rate command will limit DHCP packets on untrusted ports (cisco Systems, n.d.). Cisco recommend a maximum of 100 packets per second and any port that exceeds its limit will be placed into the error-disabled state (Cisco Systems, n.d.). DHCP snooping can also be configured to drop requests where the Ethernet source MAC does not match the client hardware address (chaddr) in the DHCP message thus negating the effect of tools that simply change that field (Cisco Systems, n.d.). Port security limits the number of MAC addresses that a port can learn and 802.1X or some other form of network access control will prevent unauthenticated devices from even sending DHCP traffic (SecureW2, n.d.). Administrators should also be alerting on scope utilisation and on bursts of DISCOVER messages from a large number of new MAC addresses (a pattern which detection rules such as Elastic's will treat as a likely precursor to a rogue server) (Elastic, n.d.-a).

Issue 2: Rogue DHCP Servers (DHCP Spoofing)

Vulnerability and exploitation:

 As DHCP has no authentication at all a client will accept a valid OFFER from whichever server responds and so any machine on the segment can respond. RFC 2131 recognises that an unauthorised server can easily hand a client out bad addresses, bad routes and bad name servers thus giving the attacker a very early foothold (Droms, 1997). The attacker runs a rogue server (often just after starving the real one) and issues leases that name the attacker's machine as the default gateway or DNS server. That puts the attacker in an adversary-in-the-middle position to be able to capture credentials that are sent over unencrypted protocols, redirect users to phishing sites or modify traffic in transit; MITRE note the same trick works against DHCPv6 clients that send INFORMATION-REQUEST messages (MITRE, n.d.). This has actually happened in the wild. In 2008 a DNSChanger variant was found which would install a raw packet driver on the infected PC, sit and watch for DHCP Discover messages and then race the legitimate server to respond with an offer that would point all the other machines on the LAN at the malicious DNS servers (Zdrnja, 2008).

Defensive measures:

 DHCP snooping is the main defence. All switch ports are untrusted by default and only ports which are connected to a real DHCP server or are uplinks are marked as trusted with ip dhcp snooping trust. DHCPOFFER and DHCPACK messages from a server arriving on an untrusted port are dropped (Cisco Systems, n.d.). The resulting binding table is also used by Dynamic ARP Inspection which will block the ARP spoofing that attackers will often use in conjunction with a gateway takeover (Cisco Systems, n.d.). IPv6 networks require the equivalent in the form of DHCPv6-Shield which will filter the DHCPv6 server messages at layer 2 (apart from those arriving on the trusted ports), and RA Guard is required as rogue router advertisements are a separate attack vector (Gont et al., 2015). In a Windows domain you can authorise the DHCP servers in Active Directory which will stop unauthorised Windows DHCP servers from handing out addresses, but again it does nothing to stop Linux hosts, consumer routers or malware so it's just an additional layer of defence on top of the switch level controls (Microsoft, n.d.). Finally monitoring should be in place to alert on two servers responding to the same transaction and on clients receiving unexpected gateway and DNS values (MITRE, n.d.; Elastic, n.d.-b).

Issue 3: Malicious DHCP Options

Vulnerability and Exploitation:

Beyond an address, a DHCP lease carries options that the client applies automatically; if an attacker controls the lease, they can control much of the client's network configuration. The clearest example is TunnelVision (CVE-2024-3661), published by Leviathan Security Group in May 2024 and rated 7.6 under CVSS v3 (Red Hat, n.d.). Option 121 (classless static routes) lets a server install routes on the client, so an attacker who wins the lease pushes routes more specific than the VPN's default route, such as two /1 prefixes that together cover all IPv4 traffic. The operating system then sends that traffic out the physical interface unencrypted, while the VPN still reports as connected and its kill switch never triggers (Moratti & Cronce, 2024). The technique works on Windows, Linux, macOS, and iOS regardless of VPN protocol; Android is unaffected because it does not implement option 121 (Moratti & Cronce, 2024). Option data can also attack the software that parses it: CVE-2018-1111, reported by Felix Wilhelm of Google, was a command injection flaw in a NetworkManager script shipped with Red Hat's DHCP client that let a malicious or spoofed DHCP response run arbitrary commands as root on RHEL 6 and 7 (Red Hat, 2018).

Defensive Measures:

Both of the attacks require the victim to accept the attacker's lease. On networks that an organisation controls the organisation's own rogue server defences from [Issue 2](http://#issue-2-rogue-dhcp-servers-dhcp-spoofing) (DHCP snooping, ARP protection and port security) are the first line of defence and that's precisely what Leviathan recommends to network operators (Moratti & Cronce, 2024). The more difficult case is on untrusted networks (hotel or airport wi-fi for example) where no-one on the user's side has any control over the switch. In that case the VPN client itself has to be able to resist route injection. The best fix is to run the tunnel in a separate network namespace, a decent fallback is to have host firewall rules that will only allow traffic on the physical interface to the DHCP and VPN servers and ignoring option 121 whilst the VPN is active will also work (though it may break some legitimate connectivity) (Moratti & Cronce, 2024). Organisations should look for VPN products that have shipped TunnelVision mitigations and keep their internal services on HTTPS so that any traffic that is leaked will be encrypted. For option parsing bugs the solution is prompt patching of the DHCP client. For CVE-2018-1111 Red Hat shipped an updated dhclient package and noted that removing the vulnerable script would block the attack at the cost of some of the DHCP supplied options (Red Hat, 2018).

References

Cisco Systems. (n.d.). Configuring DHCP snooping (Cisco IOS Software Release 12.2SX). https://www.cisco.com/en/US/docs/general/Test/dwerblo/broken_guide/snoodhcp.html

Droms, R. (1997). Dynamic Host Configuration Protocol (RFC 2131). Internet Engineering Task Force. https://www.rfc-editor.org/rfc/rfc2131

Elastic. (n.d.-a). Potential DHCP starvation via high client MAC cardinality. Elastic Security prebuilt detection rules. https://www.elastic.co/guide/en/security/8.19/potential-dhcp-starvation-via-high-client-mac-cardinality.html

Elastic. (n.d.-b). Multiple DHCP servers responding to the same transaction. Elastic Security prebuilt detection rules. https://www.elastic.co/guide/en/security/8.19/multiple-dhcp-servers-responding-to-the-same-transaction.html

Gont, F., Liu, W., & Van de Velde, G. (2015). DHCPv6-Shield: Protecting against rogue DHCPv6 servers (RFC 7610, BCP 199). Internet Engineering Task Force. https://www.rfc-editor.org/rfc/rfc7610

Microsoft. (n.d.). DHCP server authorization. Microsoft Learn. https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2008-R2-and-2008/dd296633(v=ws.10)

MITRE. (n.d.). Adversary-in-the-Middle: DHCP spoofing (T1557.003). MITRE ATT&CK. https://attack.mitre.org/techniques/T1557/003/

Moratti, L., & Cronce, D. (2024, May 6). TunnelVision (CVE-2024-3661): How attackers can decloak routing-based VPNs for a total VPN leak. Leviathan Security Group. https://www.leviathansecurity.com/blog/tunnelvision

Red Hat. (n.d.). CVE-2024-3661. Red Hat Customer Portal. https://access.redhat.com/security/cve/CVE-2024-3661

Red Hat. (2018, May 14). DHCP client script code execution vulnerability: CVE-2018-1111. Red Hat Customer Portal. https://access.redhat.com/security/vulnerabilities/3442151

SecureW2. (n.d.). DHCP starvation attacks: How they work and how to stop them. https://securew2.com/blog/dhcp-starvation-attacks

Zdrnja, B. (2008, December 4). Rogue DHCP servers. SANS Internet Storm Center. https://isc.sans.edu/diary/Rogue+DHCP+servers/5434