# Testing

The tool runners are interactive by nature, so the test suite focuses on the
**framework** around them, never on the wrapped security tools.

## CI checks

Four checks run on every push and pull request:

1. **`bash -n`** syntax check on every `.sh` file.
2. **shellcheck** with `-e SC1091 -e SC2034` (dynamic sources and the unused
   exported colour variables are expected). Pinned to `ludeeus/action-shellcheck@2.0.0`.
3. **Smoke test**, sources the entire `lib/` without running the loop and
   verifies the expected functions are registered.
4. **bats suite**, the unit tests under `tests/`.

## Running the tests locally

```bash
# Debian / Ubuntu / Kali
sudo apt-get install -y bats
bats tests/
```

## What the suite covers

| File | Covers |
|------|--------|
| `core.bats` | colour degradation on non-TTY, load guard, `SANDEVISTAN_TOOLS_DIR` default and override |
| `installer.bats` | `prompt_yesno`, `prompt_value`, `maybe_sudo`, the `ensure_command` gate |
| `ui.bats` | banner and menu rendering helpers |
| `entrypoint.bats` | source guard (the loop never starts on source) and the dispatcher |

`tests/test_helper.bash` is the shared bootstrap. It resolves the repo root,
forces a predictable `TERM`, and exposes `load_libs()` to source the libraries
into the test shell.

## Conventions for new tests

- Tests must never invoke a wrapped security tool. Assert on the helper that
  surrounds it.
- Adding a tool usually needs **no** new test: the smoke test and
  `entrypoint.bats` already assert every module menu is registered.
- Add a bats case only when you introduce a new helper in `lib/`.

To make an installable command deterministic without touching the network,
override a builtin inside the test (for example `id() { echo 0; }` to exercise
the root branch of `maybe_sudo`), or feed input through a here-string
(`run prompt_yesno "Q?" <<< "yes"`).
