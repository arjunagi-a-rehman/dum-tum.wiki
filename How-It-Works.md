# How It Works

## The decision tree

```
Enter pressed
    │
    ├─ English sentence?           → AI → confirm
    │
    ├─ Unknown command?
    │     multi-word English       → AI → confirm
    │     close typo + read-only   → auto-run
    │     close typo + anything    → confirm only
    │     else                     → AI → confirm
    │
    └─ Known command failed?
          typo'd file arg (safe)   → fix path + re-run
          multi-tool usage error   → AI → confirm
```

## The two stages

**Stage 1 — local fuzzy matching.** Instant, offline, never touches the network. Close typos of read-only commands (`sl` → `ls`) auto-run. Close typos of anything else (`gti status` → `git status`) ask for confirmation first. Destructive commands like `kil 1234` → `kill 1234` are **never** auto-run — confirm prompt only.

**Stage 2 — optional AI.** Plain English and unresolvable input go to the configured provider. AI output **never** auto-runs: Enter to run, `e` to edit, `n` to cancel.

Confirmed suggestions are handed back to the shell's normal editor instead of being evaluated inside the hook. zsh uses its native `accept-line` widget; Bash 4+ uses a private Readline accept sequence. This preserves normal command display, output, history, pre-execution hooks, and edit behavior.

## Examples

| You type | What happens |
| --- | --- |
| `sl` | auto-runs `ls` — local, offline, instant |
| `gti status` | close match, but not read-only → **confirms first** |
| `kil 1234` | **never** auto-runs `kill` — confirm prompt only |
| `cat dcoument.txt` | fuzzy-matches the filename on safe commands |
| `list all files` | AI suggests `ls -la` → you confirm |
| `create a python venv` | AI suggests the command → you confirm |
| `fix` | AI-corrects whatever just failed |

## Architecture

| Path | Role |
| --- | --- |
| `src/fixit.zsh` · `src/fixit.bash` | shell adapters — hook `accept-line` / `command_not_found_handler` |
| `src/fixit-common.sh` | shared fuzzy + AI core |
| `src/fixit-ai.py` | AI payload/extract helper (python3) |
| `install.sh` | macOS + Linux installer |
| `bin/dum-tum.js` | `npx` entrypoint — execs `install.sh` |

The zsh adapter hooks `accept-line`, so interception happens the moment you press Enter — before the shell rejects anything. Bash uses Readline bindings, a DEBUG trap, and `command_not_found_handler`; Bash 4+ is required for the full Enter-hook experience.

## Context collection

For AI requests, dum-tum builds a compact project-aware prompt containing the OS and shell, cwd, the first 20 `ls -al` entries, detected package scripts or Make targets, up to 30 aliases, and the task or failed input. Known secret patterns and terminal control bytes are removed before the request is sent.
