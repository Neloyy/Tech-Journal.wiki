# Password Cracking with John the Ripper and Hashcat

## Grabbing Password Hashes

On a Linux system, password hashes are stored in `/etc/shadow`. You need root to read it:
```bash
sudo cat /etc/shadow
```

To grab only accounts that actually have a hash (some lines have `*` or `!` meaning no password/locked):
```bash
sudo grep -v ':\*\|:!' /etc/shadow
```

To extract just the hash field:
```bash
sudo grep -v ':\*\|:!' /etc/shadow | cut -d: -f1,2
```

To save those to a file:
```bash
sudo grep -v ':\*\|:!' /etc/shadow | cut -d: -f1,2 > hashes_only.txt
```

---

## The Shadow File Format

Each line in `/etc/shadow` follows this structure:
```
username:$id$rounds=N$salt$hash:lastchange:min:max:warn:inactive:expire
```

### Example Entry:
```
boromir:$6$rounds=1000$UvKLGar/VWtqFGCE$DcfWOzRolV4T6GABOUOFFXfg4lpm...:19143:0:99999:7:::
```

| Field | Value | Meaning |
|-------|-------|---------|
| Username | `boromir` | Account name |
| Algorithm ID | `$6$` | SHA-512 |
| Rounds | `rounds=1000` | Hash iterations |
| Salt | `UvKLGar/VWtqFGCE` | Random salt value |
| Hash | `DcfWOz...` | The hashed salt+password |

### Algorithm ID Reference

| ID | Algorithm | Hashcat Flag |
|----|-----------|--------------|
| `$1$` | MD5 | `-m 500` |
| `$5$` | SHA-256 | `-m 7400` |
| `$6$` | SHA-512 | `-m 1800` |
| `$y$` | yescrypt | `-m 7400` |

Full reference: [Hashcat Example Hashes](https://hashcat.net/wiki/doku.php?id=example_hashes)

---

## Using Unshadow

`unshadow` combines `/etc/passwd` and `/etc/shadow` into a single file 
that John the Ripper can read. Without this step, JtR cannot associate 
usernames with their hashes.
```bash
unshadow etc_passwd.txt etc_shadow.txt > unshadowed.txt
```

To filter for specific users only:
```bash
grep -E "gandalf|boromir|galadriel" etc_shadow.txt > shadow_filtered.txt
grep -E "gandalf|boromir|galadriel" etc_passwd.txt > passwd_filtered.txt
unshadow passwd_filtered.txt shadow_filtered.txt > unshadowed_filtered.txt
```

---

## Cracking with John the Ripper

### Basic Usage
```bash
john --wordlist=/usr/share/wordlists/rockyou.txt unshadowed.txt
```

### With a Targeted Wordlist

Build a themed wordlist from rockyou first to save time:
```bash
cat /usr/share/wordlists/rockyou.txt | grep -iE "gandalf|boromir|shire" > themed.txt
john --wordlist=themed.txt unshadowed.txt
```

### Show Cracked Passwords
```bash
john --show unshadowed.txt
```

### Notes
- JtR auto-detects the hash type from the `$id$` field
- SHA-512 with rounds is slow — use targeted wordlists
- Warnings about HMAC-SHA256/512 are normal, not errors
- Results are saved in `~/.john/john.pot`

---

## Cracking with Hashcat

Hashcat is generally faster than JtR, especially with GPU acceleration.

### Basic Usage
```bash
hashcat -m 1800 -a 0 -o cracked.txt unshadowed.txt /usr/share/wordlists/rockyou.txt
```

### Flags Explained

| Flag | Value | Meaning |
|------|-------|---------|
| `-m` | `1800` | Hash type (SHA-512 = $6$) |
| `-a` | `0` | Attack mode (0 = wordlist) |
| `-o` | `cracked.txt` | Output file for cracked passwords |

### Verify the -m Flag
```bash
hashcat -h | grep 1800
```

### View Results
```bash
cat cracked.txt
```

Output format is `hash:plaintext`.

### Matching $id$ to Hashcat -m Flag

| Shadow ID | Algorithm | Hashcat `-m` |
|-----------|-----------|--------------|
| `$1$` | MD5 | `500` |
| `$5$` | SHA-256 | `7400` |
| `$6$` | SHA-512 | `1800` |
| `$y$` | yescrypt | `7400` |

Always check the `$id$` field in your shadow file first, 
then match it to the correct `-m` flag.

---

## Verifying a Hash with Python

Once you have a cracked password, you can verify it reproduces 
the correct hash using Python:
```bash
pip install passlib --break-system-packages
```
```python
from passlib.hash import sha512_crypt
result = sha512_crypt.using(rounds=1000, salt='UvKLGar/VWtqFGCE').hash('BoRomir2000Z')
print(result)
```

The output should match the hash in `/etc/shadow` exactly.

---

## References

- [Hashcat Example Hashes](https://hashcat.net/wiki/doku.php?id=example_hashes) 
  — Maps $id$ codes to algorithms and hashcat -m flags
- [Linux shadow(5) man page](https://www.man7.org/linux/man-pages/man5/shadow.5.html) 
  — Official shadow file format documentation
- [John the Ripper Documentation](https://www.openwall.com/john/doc/) 
  — Official JtR docs
- [Hashcat Wiki](https://hashcat.net/wiki/) 
  — Full hashcat documentation