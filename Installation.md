# Installation

**Supported:** macOS + Linux (Ubuntu, Debian, Fedora, Arch) · zsh + bash

**Requires:** zsh or bash 4+, `python3`, `curl`

> On macOS, `/bin/bash` 3.2 is too old for the Enter-hook — typo fixing still works, or install Homebrew bash 5 for the full experience.

## One-command install

```bash
npx dum-tum
```

Or without Node:

```bash
curl -fsSL https://raw.githubusercontent.com/arjunagi-a-rehman/dum-tum/main/install.sh | bash
```

The installer:

1. Detects your login shell
2. Installs dependencies
3. Finds `opencode`/`codex` on your PATH
4. Lets you pick a provider and model
5. Smoke-tests the provider
6. Writes your rc file (`chmod 600`)

Then:

```bash
source ~/.zshrc   # or open a new tab
sl
list all files
```

## Non-interactive

```bash
./install.sh --yes --provider opencode --model anthropic/claude-sonnet-4
./install.sh --yes --provider openrouter --key sk-or-v1-...
./install.sh --yes --provider none          # local typo fixing only
./install.sh --uninstall
```

## Manual install

```bash
git clone https://github.com/arjunagi-a-rehman/dum-tum.git
mkdir -p ~/.local/share/fixit
cp dum-tum/src/* ~/.local/share/fixit/
echo 'source "$HOME/.local/share/fixit/fixit.zsh"' >> ~/.zshrc
```

## After updating

```bash
source ~/.zshrc   # or re-run the installer
```
