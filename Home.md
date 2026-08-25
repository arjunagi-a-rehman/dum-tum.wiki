# dum-tum wiki

[![npm version](https://img.shields.io/npm/v/dum-tum.svg)](https://www.npmjs.com/package/dum-tum)

**The shell fixer with no trigger key.** Just type what you mean and press Enter.

```bash
$ sl
# → runs ls

$ where is the reno folder
…resolving
→ find . -type d -iname "*reno*"
[Enter] run  ·  [e] edit  ·  [n] cancel
```

No `f`. No `??`. No `sgpt "..."`. No mode switch. dum-tum hooks `accept-line` — the moment you press Enter, before your shell rejects anything. Typos get fixed locally and instantly. Plain English gets routed to AI. Everything else runs exactly as it always did.

**Install:**

```bash
npx dum-tum@latest
```

Since **v0.0.5**, confirmed AI suggestions are submitted through zsh or Bash's normal line editor: Enter runs, `e` keeps the command editable, and `n` cancels.

## Pages

| Page | What it covers |
| --- | --- |
| [[Installation]] | install, update, shell support, manual install, uninstall |
| [[Configuration]] | `FX_*` variables, providers, models |
| [[How-It-Works]] | The accept-line decision tree |
| [[Safety-and-Privacy]] | What auto-runs, what's sent, what's redacted |
| [[Troubleshooting]] | Common symptoms and fixes |
| [[Development]] | Repo layout, tests, releasing |

## Why this is different

Every other terminal fixer makes you *ask* for help. dum-tum doesn't.

| Tool | How you invoke it |
| --- | --- |
| thefuck | run the command, then type `fuck` |
| pay-respects | run the command, then press `F` |
| ShellGPT | `sgpt "list all files"` |
| ai-shell | `ai list all files` |
| Copilot CLI | `gh copilot suggest "..."` |
| **dum-tum** | **you just type. Enter.** |

It also doesn't demand another API key: if you already have `opencode`, `claude` (Claude Code), or `codex` installed and logged in, dum-tum can reuse that authentication. OpenRouter, OpenAI, Anthropic, and Gemini API-key providers are also supported. Local-only mode works with no AI at all.

## Quick links

- [npm package](https://www.npmjs.com/package/dum-tum)
- [v0.0.5 release](https://github.com/arjunagi-a-rehman/dum-tum/releases/tag/v0.0.5)
- [Contributing guide](https://github.com/arjunagi-a-rehman/dum-tum/blob/main/CONTRIBUTING.md)
- [Security policy](https://github.com/arjunagi-a-rehman/dum-tum/blob/main/SECURITY.md)
