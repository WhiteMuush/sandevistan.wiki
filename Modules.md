# Modules

SANDEVISTAN groups its tools into six modules, reachable from the main menu.
Each module is one file under `lib/modules/`. Every tool is installed lazily on
first use, after a confirmation prompt.

## 1. Network Reconnaissance

Discovery and footprinting: map targets and enumerate services.

| Tool | Purpose | Install |
|------|---------|---------|
| Nmap | Port and service scanning | apt |
| Masscan | High-rate port scanning | apt |
| Recon-ng | Recon framework | apt |
| Amass | Subdomain enumeration | apt |
| Sublist3r | Subdomain enumeration | apt |
| theHarvester | OSINT email/host gathering | apt |
| dirb | Web content discovery | apt |
| dnsenum | DNS enumeration | apt |
| WhatWeb | Web technology fingerprinting | apt |

## 2. Vulnerability Scanning

Automated checks across web and network surfaces.

| Tool | Purpose | Install |
|------|---------|---------|
| Nikto | Web server scanner | apt |
| Nuclei | Template-based scanner | go |
| Wapiti | Web app scanner | apt |
| sqlmap | SQL injection | apt |
| XSStrike | XSS detection | git + pip |
| Commix | Command injection | git |
| WPScan | WordPress scanner | gem |

## 3. Exploitation Framework

Frameworks and targeted exploit tools to validate findings and gain access.

| Tool | Purpose | Install |
|------|---------|---------|
| Metasploit Framework | Exploitation framework | official installer |
| SearchSploit | Exploit-DB search | git + symlink |
| RouterSploit | Embedded device exploitation | git + pip |
| BeEF | Browser exploitation | git + bundle |
| AutoSploit | Automated exploitation | git + pip |
| SPARTA | GUI network infrastructure | git + apt deps |
| Sn1per | Attack-surface recon | git installer |

## 4. Post-Exploitation

Lateral movement, persistence and deeper enumeration after compromise.

| Tool | Purpose | Install |
|------|---------|---------|
| PEASS-ng (LinPEAS / WinPEAS) | Privilege escalation enumeration | git |
| LaZagne | Local credential recovery | git |
| Mimikatz | Windows credential extraction | GitHub release download |
| Evil-WinRM | WinRM shell | gem |
| PowerSploit | PowerShell post-exploitation | git |
| Linux Smart Enumeration | Linux enumeration | git |
| Impacket | Network protocol toolkit | git + pip |

## 5. Credential Harvesting

Password cracking, capture and network credential abuse.

| Tool | Purpose | Install |
|------|---------|---------|
| hashcat | GPU password cracking | apt |
| John the Ripper | Password cracking | apt |
| Hydra | Network brute-force | apt |
| CrackMapExec / NetExec | AD/SMB swiss-army knife | apt |
| Responder | LLMNR/NBT-NS poisoning | git |
| CredMaster | Cloud password spraying | git + pip |
| BruteSpray | Service brute-force from Nmap output | git + pip |

## 6. Payload Generation

Generators and obfuscators for custom payloads.

| Tool | Purpose | Install |
|------|---------|---------|
| msfvenom | Payload generation | Metasploit installer |
| Veil-Framework | AV-evasion payloads | git + setup |
| TheFatRat | Backdoor/payload builder | git + setup |
| Shellter | PE injection | apt |
| Hoaxshell | PowerShell reverse shell | git + pip |
| Donut | Shellcode from .NET assemblies | git + make |
| ScareCrow | EDR-evasion loader | go |

## How a tool runs

Each tool has a `<module>_run_<tool>` function. The flow is always the same:

1. Ensure the tool exists (`ensure_command` for binaries, `ensure_repo` for
   git-cloned tools), prompting to install if missing.
2. Prompt for the inputs it needs (target, wordlist, interface, ...).
3. Run the tool with those inputs.

See [Architecture](Architecture) for the helpers behind this, and
[Adding a Tool](Adding-a-Tool) to add your own.
