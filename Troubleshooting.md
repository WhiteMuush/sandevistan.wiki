# Troubleshooting

## "sudo not available; running as current user."

`maybe_sudo` could not find `sudo` and you are not root. The command runs as the
current user, which is fine inside containers but may fail for system-wide
installs. Run as root or install `sudo`.

## A Go-based tool is "not found" right after install

`go install` places binaries in `~/go/bin`. SANDEVISTAN adds this to `PATH` for
the current session, but a new shell will not have it. Add it permanently:

```bash
export PATH="$PATH:$HOME/go/bin"
```

Affects Nuclei and ScareCrow.

## apt cannot find a package (recon-ng, sublist3r, ...)

Some packages are only in Kali/Parrot repositories, not stock Ubuntu/Debian.
Either run on a security-focused distro or install the tool from its upstream
repository manually.

## Colours look broken or show escape codes

Colours come from `tput` and only activate on a TTY. If you piped or redirected
output, codes are stripped on purpose. If they appear raw in an interactive
terminal, your `TERM` may be unset; try `export TERM=xterm`.

## A cloned tool is out of date

Git-cloned tools live under `SANDEVISTAN_TOOLS_DIR` (default `~/tools`).
SANDEVISTAN pulls the latest on re-run when possible. To force a clean state,
delete the tool's directory and run it again to re-clone.

## The menu exits or misbehaves on bad input

Invalid menu choices are handled (a warning, then the menu redraws). If the
whole script exits unexpectedly, run it with `bash -x sandevistan.sh` and open
an issue with the trace, your distro (`lsb_release -a`) and Bash version.

## Tests fail locally but pass in CI (or vice versa)

Ensure `bats` is installed (`apt-get install -y bats`) and run from the repo
root: `bats tests/`. The suite forces a predictable `TERM`; a very minimal
environment without `ncurses` terminfo can still break `clear`/`tput`.

## "Couldn't open a raw socket" (nmap or masscan QUITTING)

You are almost certainly inside the **rootless** podman box (the default on
Fedora, Bazzite and similar hosts). The container is granted `NET_RAW`, but the
capability is ineffective over the host's network namespace, so raw-socket
scans cannot open a socket, even as root inside the box.

SANDEVISTAN handles this automatically: nmap falls back to an unprivileged TCP
connect scan, and masscan (which has no connect-scan mode) is skipped with a
message. For a real SYN scan, OS detection or masscan, run the toolkit natively
on a Debian/Kali host, or use a rootful container.
