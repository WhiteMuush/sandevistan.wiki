# Installation

## Requirements

- **Bash 5.x** (the project targets modern Linux distros: Kali, Parrot, Ubuntu, ...)
- **git**
- A package manager for the tools you intend to use (`apt`, `gem`, `go`, `pip3`)
- Optionally **sudo** for system-wide installs (SANDEVISTAN falls back to the
  current user when sudo is unavailable)

SANDEVISTAN itself is pure Bash and has no build step. The third-party tools are
installed lazily, only when you first run them, and only after you confirm.

## Quick start

```bash
git clone https://github.com/WhiteMuush/sandevistan.git
cd sandevistan
chmod +x sandevistan.sh
./sandevistan.sh
```

You are dropped into the main menu. Pick a module, pick a tool. If the tool is
not installed, SANDEVISTAN asks before installing it.

## Where tools are installed

Git-cloned tools land in `~/tools` by default. Override the location by exporting
`SANDEVISTAN_TOOLS_DIR` before launching:

```bash
export SANDEVISTAN_TOOLS_DIR=/opt/sandevistan-tools
./sandevistan.sh
```

Tools installed as system packages (via `apt`, `gem`, `go install`) go wherever
their package manager places them, and end up on your `PATH`.

## Colours and terminals

Colours use `tput` when a TTY is attached. When output is piped or redirected,
colour codes degrade to empty strings so logs stay clean.

## Uninstalling

SANDEVISTAN does not track what it installed. To remove cloned tools, delete the
directory you pointed `SANDEVISTAN_TOOLS_DIR` at (or `~/tools`). System packages
are removed with your package manager.
