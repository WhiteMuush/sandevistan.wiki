# Architecture

SANDEVISTAN favours readability and predictable extension points over
abstraction, so a new tool integration is usually one focused PR.

## Layout

```
sandevistan.sh             thin entry point: sources lib/ and starts the loop
lib/
  core.sh                  colours, constants, project metadata
  ui.sh                    ASCII art, banners, menu rendering
  installer.sh             prompts, logging, install/run helpers
  modules/
    recon.sh
    vulnerability.sh
    exploitation.sh
    postexploit.sh
    credentials.sh
    payload.sh
tests/                     bats unit suite
docs/                      ARCHITECTURE.md, ADDING_A_TOOL.md
```

Every file under `lib/` is **source-only**. It never runs by itself. The entry
point is the only executable script.

## Boot sequence

1. `sandevistan.sh` resolves its own directory into `SANDEVISTAN_ROOT`.
2. It sources, in dependency order: `core.sh`, `ui.sh`, `installer.sh`, then
   every `lib/modules/*.sh`.
3. `main_loop` runs an infinite read-render-dispatch loop until the user chooses
   LEAVE.

Each library is idempotent: a `SANDEVISTAN_<NAME>_LOADED` guard prevents
double-sourcing. The main loop only starts when the script is executed directly,
not when it is sourced (which is what makes the tests and the CI smoke test
possible).

## Strict mode

Scripts use `set -uo pipefail`, deliberately without `set -e`. The interactive
loop must survive commands that exit non-zero (cancelled prompts, failed scans,
Ctrl+C inside a subcommand).

## The two install helpers

Almost every tool falls into one of two buckets.

### `ensure_command <bin> <install_callback>`

For tools shipped as a binary on `PATH` (apt, gem, go, distro scripts).

```bash
ensure_command "nmap" "install_apt nmap" || return 0
nmap "$target"
```

If the binary is missing, it prompts and runs the callback. The callback is any
shell expression: `install_apt`, `install_gem`, `install_go`, or a custom
function.

### `ensure_repo <repo_url> <dest_dir> [post_install_callback]`

For tools cloned from GitHub. The optional callback runs once, right after a
fresh clone (for example to install Python dependencies).

```bash
local dest="${SANDEVISTAN_TOOLS_DIR}/XSStrike"
ensure_repo "https://github.com/s0md3v/XSStrike.git" "$dest" \
    "install_pip_requirements ${dest}" || return 0
python3 "${dest}/xsstrike.py" -u "$target"
```

## Logging helpers

| Helper | Meaning |
|--------|---------|
| `log_step` | A major action begins |
| `log_info` | Informational hint |
| `log_warn` | Non-fatal warning (stderr) |
| `log_error` | Action failed (stderr) |
| `log_success` | Action completed |

They share a consistent visual style and degrade gracefully when stdout is not a
TTY.

## Input helpers

| Helper | Purpose |
|--------|---------|
| `prompt_yesno "Q?"` | Yes/No prompt, returns 0 on yes |
| `prompt_value "Q"` | Read a value, no default |
| `prompt_value "Q" "d"` | Read a value with default `d` |
| `shell_prompt` | Print the `user@nexus:~$` prompt |

For passwords use `read -rsp` directly to avoid echoing.

## Privilege escalation

Use `maybe_sudo <cmd...>` instead of hard-coding `sudo`. It runs directly when
already root, prefers `sudo` otherwise, and falls back to a plain call with a
warning when neither applies.
