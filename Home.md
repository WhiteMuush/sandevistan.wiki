# SANDEVISTAN Wiki

**SANDEVISTAN** is a unified, cyberpunk-themed cybersecurity toolkit. It wraps
a curated set of offensive-security tools behind a single interactive menu, so
reconnaissance, vulnerability scanning, exploitation, post-exploitation,
credential work and payload generation all live in one place instead of a dozen
separate workflows.

This wiki explains how to install it, how it is built, what each module ships,
and how to extend or test it.

> **For authorized security testing and education only.** You must have explicit
> permission for any target you touch. See the [Disclaimer](#disclaimer) below.

## Navigation

- **[Installation](Installation)** , requirements, quick start, where tools land
- **[Modules](Modules)** , the six modules and every tool inside them
- **[Architecture](Architecture)** , boot sequence, the two install helpers, logging
- **[Adding a Tool](Adding-a-Tool)** , the one-PR recipe to integrate a new tool
- **[Testing](Testing)** , the bats suite and CI checks
- **[Troubleshooting](Troubleshooting)** , common issues and fixes

## At a glance

| | |
|---|---|
| **Entry point** | `sandevistan.sh` (thin launcher) |
| **Implementation** | `lib/` (core, ui, installer, modules) |
| **Modules** | 6 (recon, vulnerability, exploitation, post-exploit, credentials, payload) |
| **Install backends** | apt, gem, go, git clone, pip |
| **Default tool dir** | `~/tools` (override with `SANDEVISTAN_TOOLS_DIR`) |
| **Tests** | bats suite under `tests/` |
| **License** | MIT |

## Quick start

```bash
git clone https://github.com/WhiteMuush/sandevistan.git
cd sandevistan
chmod +x sandevistan.sh
./sandevistan.sh
```

SANDEVISTAN orchestrates third-party tools and may need `sudo` to install them.
It always asks for confirmation before each install.

## Disclaimer

This tool is intended for **educational purposes and authorized security testing
only**. The authors accept no responsibility for misuse, damage or legal
consequences. Ensure you have explicit permission and comply with all applicable
laws.
