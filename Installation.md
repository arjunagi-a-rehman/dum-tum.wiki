# Installation

**Supported:** macOS + Linux (Ubuntu, Debian, Fedora, Arch) · zsh + Bash

**Requires:** `python3`, `curl`, and either zsh 5+ or Bash 4+

> On macOS, `/bin/bash` 3.2 is too old for the Enter-hook — typo fixing still works, or install Homebrew bash 5 for the full experience.

## One-command install

```bash
npx dum-tum@latest
```

Or without Node:

```bash
curl -fsSL https://raw.githubusercontent.com/arjunagi-a-rehman/dum-tum/main/install.sh | bash
```

The curl command follows `main`. Use `npx dum-tum@latest` when you specifically want the latest published npm release.

The installer:

1. Detects your login shell
2. Installs dependencies
3. Finds `opencode`/`claude`/`codex` on your PATH
4. Lets you pick a provider and model
5. Smoke-tests the provider
6. Writes your rc file (`chmod 600`)

Then:

```bash
exec zsh          # or open a new tab
sl
list all files
```

## Updating an existing installation

Run the same installer again:

```bash
npx dum-tum@latest
```

It replaces the helper scripts in `~/.local/share/fixit` and updates the existing marked rc-file block without adding a duplicate. Restart the active shell so the updated functions are loaded:

```bash
exec zsh          # or: exec bash
```

The installed npm package is only the installer entrypoint; the active shell helper lives under `FIXIT_HOME`.

## Non-interactive

```bash
./install.sh --yes --provider opencode --model anthropic/claude-sonnet-4
./install.sh --yes --provider openrouter --key sk-or-v1-...
./install.sh --yes --provider openai --key sk-...
./install.sh --yes --provider anthropic --key sk-ant-...
./install.sh --yes --provider gemini --key AIza...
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

## Shell support

| Shell | Support |
| --- | --- |
| zsh 5+ on macOS or Linux | Full Enter hook, confirmation, edit, and cancel behavior |
| Bash 4+ on Linux or macOS | Full Enter hook, confirmation, edit, and cancel behavior |
| macOS `/bin/bash` 3.2 | Local typo handling only; use zsh or install Homebrew Bash 5 for the Enter hook |
