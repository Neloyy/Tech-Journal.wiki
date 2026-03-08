default scan: `sudo nmap IP`

port scan" `sudo nmap -p (port) IP` to do range scan add a port-port, to select multiple ports use ,

## Flags

-sV Attempts to determine the version of the service running on port
-sC default scripts to identify what's actually running on open ports

-Pn Disable host discovery. Port scan only.

-sn Disable port scanning. Host discovery only.

-A Enables OS detection, version detection, script scanning, and traceroute