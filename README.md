# pack / unpack

**Version 0.1.0** — macOS & Linux archive toolset built on `tar + xz`.

Lossless archiving that fully preserves filesystem metadata on both macOS and
Linux: permissions, ownership, extended attributes (xattrs), ACLs, and hard and
soft links. Handles large datasets (65 GB+), optional progress bars via `pv`,
voice announcements, and a universal notification hook.

---

## Features

- Full metadata preservation — permissions, ownership, xattrs, ACLs
- Hard and soft link preservation on both macOS and Linux
- macOS + Linux compatible — auto-detects platform for correct `tar` flags
- Multi-threaded compression via `xz -T0`
- Trailing-slash control: pack a folder *or* just its contents
- Progress bar support via `pv`
- Integrity verification before and after archiving
- `--where` preview: see exactly where files will land before extracting
- Voice announcements: `say` (macOS) / `spd-say` (Linux)
- `PACK_NOTIFY` hook — call any command with the result message
- Excludes macOS noise: `.DS_Store`, `.Spotlight-V100`, `.Trashes`, `__MACOSX`

---

## Prerequisites

**macOS:**
```zsh
brew install pv
```

**Linux — Debian / Ubuntu / Raspberry Pi:**
```zsh
sudo apt update && sudo apt install pv xz-utils
```

**Linux — Fedora / RHEL:**
```zsh
sudo dnf install pv xz
```

`pv` is optional (only needed for `--progress`). `xz` is required.

---

## Installation

The files ship with a `#!/usr/bin/env zsh` shebang and work as standalone
scripts out of the box. They can also be loaded as zsh autoload functions
with one small change — see Method 2.

---

### Method 1 — Standalone Script (Default)

**1. Make executable:**
```zsh
chmod +x pack unpack
```

**2. Place in your PATH:**

macOS or Linux (system-wide, requires sudo):
```zsh
sudo cp pack unpack /usr/local/bin/
```

Linux (user-local, no sudo):
```zsh
mkdir -p ~/.local/bin
cp pack unpack ~/.local/bin/

# Add to ~/.bashrc or ~/.zshrc if not already in PATH:
export PATH="$HOME/.local/bin:$PATH"
```

---

### Method 2 — zsh Autoload Function

Autoload functions are sourced directly by zsh and behave like built-in
commands. The only required change is commenting out the shebang line.

**1. Comment out or remove line 1 of each file:**
```zsh
# #!/usr/bin/env zsh   <-- comment this out for autoload use
```

**2. Copy to `~/.zfunc/`:**
```zsh
mkdir -p ~/.zfunc
cp pack unpack ~/.zfunc/
```

**3. Add this block to `~/.zshrc`:**
```zsh
# Load custom zsh functions
fpath=(~/.zfunc $fpath)
autoload -Uz ~/.zfunc/*(:t)

# Reload after editing function files
reloadfunc() {
    unfunction pack unpack 2>/dev/null
    autoload -Uz ~/.zfunc/*(:t)
    source ~/.zshrc
    echo "Functions & config reloaded."
}
```

**4. Reload your shell:**
```zsh
source ~/.zshrc
```

---

## Usage

### pack

```
pack [options] <src> [dest]
```

| Flag | Long | Description |
|------|------|-------------|
| `-c N` | `--comp N` | Compression level 1–9 (default: 6) |
| `-p` | `--progress` | Progress bar — requires `pv` |
| `-f` | `--full` | Preserve absolute paths from root |
| `-n` | `--dry-run` | List files without creating archive |
| `-v` | `--voice` | Announce result via `say` / `spd-say` |
| `-V` | `--version` | Print version |
| `-h` | `--help` | Show help |

**Trailing slash behavior:**

```zsh
pack /data/photos  backup     # archive includes the 'photos' folder node
pack /data/photos/ backup     # archive contains only the contents of photos/
```

**Examples:**

```zsh
pack ~/Documents/projects archive            # -> archive.tar.xz
pack ~/Documents/projects archive.tar.xz    # explicit dest
pack -p -c 9 ~/large-dataset backup         # max compression + progress bar
pack -n ~/data                               # dry run: list files only
pack -v ~/data backup                        # announce when done
```

---

### unpack

```
unpack [options] <src> [dest]
```

| Flag | Long | Description |
|------|------|-------------|
| `-p` | `--progress` | Progress bar — requires `pv` |
| `-f` | `--force` | Skip integrity verification before extraction |
| `-w` | `--where` | Preview destination paths (first 10 files) |
| `-n` | `--dry-run` | List archive contents without extracting |
| `-t` | `--test` | Verify archive integrity only, no extraction |
| `-v` | `--voice` | Announce result via `say` / `spd-say` |
| `-V` | `--version` | Print version |
| `-h` | `--help` | Show help |

**Examples:**

```zsh
unpack backup.tar.xz                  # extract to current directory
unpack backup.tar.xz ~/restore/       # extract to specific destination
unpack -w backup.tar.xz ~/restore/    # preview paths before extracting
unpack -t backup.tar.xz               # integrity check only
unpack -f backup.tar.xz ~/restore/    # skip verify (large trusted archives)
unpack -p backup.tar.xz ~/restore/    # progress bar
```

---

## PACK_NOTIFY Hook

Set the `PACK_NOTIFY` environment variable to any command that accepts a single
message string as its last argument. Both `pack` and `unpack` call it on
completion or failure.

```zsh
# In ~/.zshrc — send an iMessage when done
export PACK_NOTIFY="msg 5551234"

# Called automatically as:
#   msg 5551234 "Pack Finished - 4.2G"
#   msg 5551234 "Pack FAILED - archive corrupt"
#   msg 5551234 "Unpack Finished - 12G"
#   msg 5551234 "Unpack FAILED - extraction error"
```

Works with any notification tool that takes a message as its final argument:

```zsh
export PACK_NOTIFY="notify-send Archive"          # Linux desktop notification
export PACK_NOTIFY="curl -s -X POST https://..."  # webhook
export PACK_NOTIFY="logger -t pack"               # write to syslog
```

---

## Cheat Sheet

| Task | Command |
|------|---------|
| Pack folder (includes folder node) | `pack /path/to/data backup` |
| Pack contents only | `pack /path/to/data/ backup` |
| Pack with progress bar | `pack -p /path/to/data backup` |
| Pack, max compression | `pack -c 9 /path/to/data backup` |
| Dry run — list files | `pack -n /path/to/data` |
| Unpack to current directory | `unpack backup.tar.xz` |
| Unpack to specific folder | `unpack backup.tar.xz ~/restore/` |
| Preview destination paths | `unpack -w backup.tar.xz ~/restore/` |
| Test archive integrity | `unpack -t backup.tar.xz` |
| Unpack with progress bar | `unpack -p backup.tar.xz ~/restore/` |
| Skip integrity check | `unpack -f backup.tar.xz ~/restore/` |
| Reload zsh functions | `reloadfunc` |

---

## License

MIT License

Copyright (c) 2026 Netverse Social, Inc.

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
