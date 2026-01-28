# HashDump (Linux)
```
██╗    ██╗███████╗██╗   ██╗██╗████████╗███████╗ ██████╗ 
██║    ██║██╔════╝██║   ██║██║╚══██╔══╝██╔════╝██╔════╝ 
██║ █╗ ██║███████╗██║   ██║██║   ██║   ███████╗███████╗
██║███╗██║╚════██║██║   ██║██║   ██║   ╚════██║██╔═══██╗
╚███╔███╔╝███████║╚██████╔╝██║   ██║   ███████║╚██████╔╝
 ╚══╝╚══╝ ╚══════╝ ╚═════╝ ╚═╝   ╚═╝   ╚══════╝ ╚═════╝ 
```

## Overview
Linux bash tool that extracts system credential files, SSH keys, and user information to a USB drive for offline analysis.

## What It Collects

### Credential Files
- `shadow` - Password hashes (requires root)
- `passwd` - User account information
- `gshadow` - Group passwords
- `sudoers` - Sudo configuration

### SSH Keys
- Private keys from `/home/*/.ssh/`
- Root SSH keys from `/root/.ssh/`
- Organized by username

### System Information
- Currently logged in users
- Login history (last 50 entries)
- Users with login shells
- Cron jobs for all users
- Sudo group members

## Requirements
- Linux system (Ubuntu, Debian, CentOS, etc.)
- USB drive labeled **Hsociety**
- Root/sudo privileges
- Standard Unix tools

## Installation
```bash
chmod +x hashdump.sh
```

## Usage
```bash
sudo ./hashdump.sh
```

Or let it auto-elevate:
```bash
./hashdump.sh
# Script will request sudo automatically
```

Output saved to:
```
Hsociety:/HashDumps/<hostname>_YYYY-MM-DD_HH-MM-SS/
```

## Output Structure
```
HashDumps/
└── hostname_YYYY-MM-DD_HH-MM-SS/
    ├── shadow
    ├── passwd
    ├── gshadow
    ├── sudoers
    ├── sudo_users.txt
    ├── logged_in_users.txt
    ├── login_history.txt
    ├── users_with_shells.txt
    ├── ssh_keys/
    │   ├── root/
    │   │   ├── id_rsa
    │   │   └── id_rsa.pub
    │   └── username/
    │       ├── id_rsa
    │       └── authorized_keys
    ├── root_crontab.txt
    ├── username_crontab.txt
    └── README.txt
```

## Post-Processing

### Crack Password Hashes
```bash
# Using John the Ripper
unshadow passwd shadow > combined.txt
john combined.txt --wordlist=rockyou.txt

# Using Hashcat (SHA-512)
hashcat -m 1800 shadow /usr/share/wordlists/rockyou.txt

# Using Hashcat (SHA-256)
hashcat -m 7400 shadow /usr/share/wordlists/rockyou.txt
```

### Use SSH Keys
```bash
# Connect with extracted private key
chmod 600 ssh_keys/username/id_rsa
ssh -i ssh_keys/username/id_rsa user@target

# Or add to ssh-agent
ssh-add ssh_keys/username/id_rsa
```

### Analyze Users
```bash
# View users with login shells
cat users_with_shells.txt

# Check sudo access
cat sudo_users.txt

# Review login history
cat login_history.txt
```

## Hash Formats in /etc/shadow

Linux shadow file format:
```
username:$id$salt$hash:lastchange:min:max:warn:inactive:expire
```

**Hash ID Types:**
- `$1$` = MD5
- `$2a$` or `$2y$` = Blowfish
- `$5$` = SHA-256
- `$6$` = SHA-512 (most common on modern Linux)
- `$y$` = yescrypt (newer systems)

## Features
- ✓ Auto-elevates to root if needed
- ✓ Color-coded output
- ✓ Extracts SSH keys from all users
- ✓ Collects login history and cron jobs
- ✓ Creates detailed README in output
- ✓ Safe file copying with error handling

## Operational Notes
- Requires physical/remote root access
- Does not modify system files (read-only)
- SSH keys extracted without decryption
- Works on most Linux distributions
- May trigger security monitoring/IDS

## Supported Distributions
- Ubuntu / Debian
- CentOS / RHEL / Rocky Linux
- Fedora
- Arch Linux
- Alpine Linux
- Kali Linux

## ⚠️ DISCLAIMER

**FOR AUTHORIZED SECURITY RESEARCH AND LAB ENVIRONMENTS ONLY**

This tool extracts highly sensitive credential material from Linux systems.

**Legal Use Cases:**
- Authorized penetration testing with written permission
- Security research in isolated lab environments
- Red team exercises on owned/authorized systems
- Personal systems you own and control
- Educational purposes in controlled VMs

**Illegal Activities:**
- Unauthorized credential theft
- System compromise without permission
- Corporate espionage or data theft
- Identity theft
- Privilege escalation attacks on unauthorized systems

**Legal Consequences:**

Unauthorized use violates:
- Computer Fraud and Abuse Act (CFAA) - USA
- Computer Misuse Act - UK
- GDPR - European Union
- Local and international cybercrime laws

Penalties include:
- Criminal prosecution
- Significant fines
- Imprisonment
- Civil liability

**Ethical Considerations:**

Always obtain:
- Written authorization before use
- Scope agreement defining test boundaries
- Proper legal documentation
- Informed consent from system owner

**The author assumes NO responsibility for misuse, unauthorized access, or illegal activities.**

If you don't have explicit written permission to extract credentials from a system, **DO NOT USE THIS TOOL.**

## Author
**Wsuits6**  
Security research and penetration testing tooling

---

**Use responsibly. Test ethically. Document everything.**