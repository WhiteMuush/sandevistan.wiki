# Adding a Tool

A tool integration is almost always **one PR**, touching one module file, one
line in the entry point, and one section of the README. Read
[Architecture](Architecture) first.

## Step 1, pick the module

| Category | File |
|----------|------|
| Network discovery, enumeration | `recon.sh` |
| Vulnerability scanners | `vulnerability.sh` |
| Exploitation frameworks | `exploitation.sh` |
| Post-exploitation, privesc, lateral | `postexploit.sh` |
| Cracking, brute-force, spraying | `credentials.sh` |
| Payload generation, obfuscation | `payload.sh` |

If none fits, open a *Tool integration request* issue first.

## Step 2, pick the install strategy

### Pattern A, binary on PATH

```bash
recon_run_feroxbuster() {
    ensure_command "feroxbuster" "install_apt feroxbuster" || return 0
    local target
    target=$(prompt_value "Enter target URL")
    [[ -z "$target" ]] && { log_warn "URL is required."; return 0; }
    log_step "Running feroxbuster on ${target}"
    feroxbuster --url "$target"
}
```

### Pattern B, git-cloned tool

```bash
recon_run_mytool() {
    local dest="${SANDEVISTAN_TOOLS_DIR}/mytool"
    ensure_repo "https://github.com/example/mytool.git" "$dest" \
        "install_pip_requirements ${dest}" || return 0
    local target
    target=$(prompt_value "Enter target")
    [[ -z "$target" ]] && { log_warn "Target is required."; return 0; }
    log_step "Running mytool on ${target}"
    run_in_dir "$dest" python3 mytool.py -t "$target"
}
```

## Step 3, wire the menu

Add the runner to the module's `<module>_menu` dispatcher (a new numbered case)
and to the `options` array so it renders.

## Step 4, conventions

- Shebang `#!/usr/bin/env bash`, `set -uo pipefail` on executables.
- Always quote expansions: `"${var}"`.
- 4-space indent (enforced by `.editorconfig`).
- Functions `snake_case`; runners `<module>_run_<tool>`; menus `<module>_menu`.
- Prefer the `log_*` helpers over raw `echo`.
- Never commit secrets, hard-coded credentials or pre-set targets.

## Step 5, validate

```bash
find . -type f -name '*.sh' -exec bash -n {} +   # syntax
shellcheck sandevistan.sh lib/**/*.sh            # lint
bats tests/                                       # unit tests
```

All three run in CI on every PR. See [Testing](Testing).

## Step 6, document

Add the tool to the relevant section of `README.md` and, if relevant, this
wiki's [Modules](Modules) page.
