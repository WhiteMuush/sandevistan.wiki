# Modules

SANDEVISTAN groups its tools into six modules that follow the natural order of
an engagement: find the target, find the weakness, get in, dig deeper, harvest
secrets, and build the payloads that carry the access. Each module is one file
under `lib/modules/`. Every tool is installed lazily on first use, after a
confirmation prompt.

This page explains **what** each tool is and **why** you would reach for it,
including how it differs from its neighbours in the same module.

---

## 1. Network Reconnaissance

**Why this stage:** before touching anything you map the attack surface, which
hosts are alive, which ports and services answer, which subdomains and emails
exist. Good recon decides where every later stage aims.

| Tool | What it is | Why / when to use it |
|------|-----------|----------------------|
| **Nmap** | The reference port and service scanner | Your default first move. Accurate service and version detection, OS fingerprinting, and an NSE script engine. Reach for it when you want depth and reliability on a known host set. |
| **Masscan** | Asynchronous mass port scanner | When the target is a whole range or the internet and Nmap would take hours. It trades depth for raw speed (millions of packets/sec), so use it to find open ports fast, then Nmap those ports for detail. |
| **Recon-ng** | Modular OSINT framework | When recon is passive and OSINT-heavy (domains, contacts, leaks) and you want a Metasploit-style workflow with marketplace modules and a results database, rather than one-off CLI tools. |
| **Amass** | In-depth subdomain enumeration (OWASP) | The heavy hitter for attack-surface mapping: pulls from dozens of passive sources plus active brute-force and resolution. Use when subdomain coverage matters more than speed. |
| **Sublist3r** | Fast passive subdomain finder | When you want a quick subdomain list from search engines without Amass's setup or runtime. Good first pass. |
| **theHarvester** | Email, name and host OSINT | Early-engagement footprinting: gathers emails, employee names and hosts from public sources. Feeds phishing target lists and credential-spray user lists. |
| **dirb** | Web content/directory brute-forcer | When you have a web server and need to discover hidden directories and files from a wordlist. Simple and dependable for content discovery. |
| **dnsenum** | DNS enumeration | When you want DNS records, zone-transfer attempts and subdomain brute-force focused purely on DNS, in one tool. |
| **WhatWeb** | Web technology fingerprinter | First thing to run against a URL: identifies CMS, frameworks, servers and versions, which tells you which later tools (WPScan, exploits) are worth aiming. |

---

## 2. Vulnerability Scanning

**Why this stage:** once you know what is exposed, you check it for known and
common weaknesses before crafting manual exploits. These tools turn surface
into a prioritised list of issues.

| Tool | What it is | Why / when to use it |
|------|-----------|----------------------|
| **Nikto** | Web server vulnerability scanner | Fast broad sweep of a web server for dangerous files, outdated software and misconfigurations. A noisy but useful baseline scan. |
| **Nuclei** | Template-based scanner | The modern workhorse: thousands of community YAML templates for known CVEs and misconfigs, fast and low false positives. Use it whenever you want current, targeted checks across many hosts. |
| **Wapiti** | Black-box web app scanner | When you want active web-app fuzzing (SQLi, XSS, file inclusion, command injection) by crawling and injecting, without a full DAST suite. |
| **sqlmap** | Automated SQL injection | The standard once you suspect a SQLi point: detects and exploits it, dumps databases, even gets shells. Use when a parameter looks injectable. |
| **XSStrike** | Advanced XSS detection | When you specifically hunt cross-site scripting: smarter payload generation and context analysis than a generic scanner's XSS check. |
| **Commix** | Command-injection exploiter | The sqlmap equivalent for OS command injection: detects and exploits injectable parameters to run commands. Use when input may reach a shell. |
| **WPScan** | WordPress security scanner | When WhatWeb/Nikto reveals WordPress: enumerates vulnerable plugins, themes and users, the fastest path to WP-specific findings. |

---

## 3. Exploitation Framework

**Why this stage:** turn a confirmed weakness into actual access. These range
from full frameworks to targeted single-purpose exploit tools.

| Tool | What it is | Why / when to use it |
|------|-----------|----------------------|
| **Metasploit Framework** | The exploitation framework | The backbone: huge exploit/payload/post library, sessions, pivoting, meterpreter. Use it whenever a known exploit and a managed session beat doing it by hand. |
| **SearchSploit** | Offline Exploit-DB search | When you have a service and version and want to find public exploit code instantly, offline. Pairs with Nmap/WhatWeb output. |
| **RouterSploit** | Exploitation for embedded devices | When targets are routers, cameras and IoT. A Metasploit-style framework specialised in embedded-device exploits and default credentials. |
| **BeEF** | Browser exploitation framework | When the entry point is a victim browser (via XSS or a hooked page): control hooked browsers, run client-side attacks, pivot into the internal network. |
| **AutoSploit** | Automated mass exploitation | When you want to chain Shodan/Censys host discovery directly into Metasploit modules. Powerful and blunt; use only with clear authorization and scope. |
| **SPARTA** | GUI network-infra toolkit | When you prefer a visual workflow that orchestrates scanning and tooling against an infrastructure and tracks results per host. |
| **Sn1per** | Automated recon + attack surface | When you want an all-in-one automated pass (recon to vuln to light exploitation) over a target, as a force-multiplier before manual work. |

---

## 4. Post-Exploitation

**Why this stage:** you have a foothold; now you understand the host, escalate
privileges, move laterally and set up persistence.

| Tool | What it is | Why / when to use it |
|------|-----------|----------------------|
| **PEASS-ng (LinPEAS / WinPEAS)** | Privilege-escalation enumeration | First thing to run on a new shell: surfaces misconfigs, weak permissions and privesc paths on Linux (LinPEAS) or Windows (WinPEAS), colour-ranked by likelihood. |
| **LaZagne** | Local credential recovery | When you want every password stored on the host: browsers, mail, wifi, sudo caches, dozens of apps. Quick local credential loot. |
| **Mimikatz** | Windows credential extraction | The classic for Windows: dumps plaintext passwords, hashes and Kerberos tickets from memory (LSASS), enables pass-the-hash and golden tickets. Use after admin on Windows. |
| **Evil-WinRM** | WinRM shell client | When you have valid Windows creds or an NTLM hash and WinRM is open: a clean interactive shell with upload/download and script loading. Pass-the-hash supported. |
| **PowerSploit** | PowerShell post-exploitation kit | When operating on Windows via PowerShell: modules for code execution, persistence, exfiltration, recon and privesc. |
| **Linux Smart Enumeration** | Linux enumeration with levels | A lighter, more focused LinPEAS alternative: tiered output (levels 0 to 2) so you can start subtle and only go loud when needed. |
| **Impacket** | Network protocol toolkit | The Swiss-army knife for Windows/AD protocols: psexec, secretsdump, AS-REP roasting, Kerberoasting. Essential for lateral movement and credential attacks in AD. |

---

## 5. Credential Harvesting

**Why this stage:** credentials are the universal key. These tools crack
captured hashes, brute-force services and abuse network authentication.

| Tool | What it is | Why / when to use it |
|------|-----------|----------------------|
| **hashcat** | GPU password cracker | When you have hashes and a GPU: the fastest cracker, supports hundreds of hash modes. Use for serious offline cracking of MD5, NTLM, SHA, etc. |
| **John the Ripper** | CPU password cracker | When you have no strong GPU, mixed/unknown hash formats, or files to crack (ZIP, etc.). Great auto-detection and format coverage; the flexible default. |
| **Hydra** | Online network brute-forcer | When you must guess credentials against a live service (SSH, FTP, RDP, SMB, HTTP forms). Online (slow, noisy), so use with care and good wordlists. |
| **CrackMapExec / NetExec** | AD/SMB swiss-army knife | When attacking a Windows domain: password spraying, share enumeration, SAM dump and pass-the-hash across many hosts at once. The go-to for internal AD work. |
| **Responder** | LLMNR/NBT-NS/MDNS poisoner | When on the internal LAN: poisons name resolution to capture NetNTLM hashes from hosts that ask for the wrong name. Classic way to harvest creds passively. |
| **CredMaster** | Cloud password spraying | When the target is cloud auth (Office365, OWA) and you need to spray while rotating source IPs (via AWS) to dodge lockouts and rate limits. |
| **BruteSpray** | Service brute-force from scan output | When you already have an Nmap XML: it reads discovered services and auto-launches credential attacks against them, saving manual targeting. |

---

## 6. Payload Generation

**Why this stage:** delivery. These build and obfuscate the executables,
scripts and shellcode that establish or evade their way to a session.

| Tool | What it is | Why / when to use it |
|------|-----------|----------------------|
| **msfvenom** | Metasploit payload generator | The default for reverse shells and stagers in many formats (EXE, ELF, PHP, APK, raw). Use when you want a quick payload that pairs with a Metasploit handler. |
| **Veil-Framework** | AV-evasion payload generator | When a raw msfvenom payload gets flagged: Veil wraps payloads to bypass common antivirus. Use when basic payloads are caught. |
| **TheFatRat** | Backdoor/payload builder | When you want an easy menu-driven way to build backdoored executables and APKs with some evasion baked in. |
| **Shellter** | PE dynamic injector | When you want to inject a payload into a real Windows EXE so the result looks and behaves like legitimate software. Strong for stealthy Windows delivery. |
| **Hoaxshell** | PowerShell reverse shell over HTTP(S) | When you need a Windows reverse shell that blends into normal web traffic and slips past many defences that block classic shells. |
| **Donut** | Shellcode from .NET/EXE/DLL | When you need to run a .NET assembly or PE in-memory: converts it to position-independent shellcode for fileless, loader-based execution. |
| **ScareCrow** | EDR-evasion loader | When EDR, not just AV, is the obstacle: wraps shellcode in loaders that unhook and sign to evade endpoint detection. Use for hardened Windows targets. |

---

## How a tool runs

Every tool has a `<module>_run_<tool>` function with the same flow:

1. Ensure it exists (`ensure_command` for binaries, `ensure_repo` for
   git-cloned tools), prompting to install if missing.
2. Prompt for the inputs it needs (target, wordlist, interface, ...).
3. Run the tool with those inputs.

See [Architecture](Architecture) for the helpers behind this, and
[Adding a Tool](Adding-a-Tool) to add your own.
