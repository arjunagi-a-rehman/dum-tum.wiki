# Safety & Privacy

This tool runs things in your shell. That deserves a straight answer about what it will and won't do.

## Guarantees

- **Only read-only commands auto-run.** `ls`, `cat`, `pwd` and friends. Everything else asks.
- **AI output never auto-runs.** Ever. It always waits for Enter.
- **Failed-command auto-fix asks before sending.** When a broken `git`/`npm`/`docker` command would go to AI, you get `Send this failed command? [y/N]` first. Nothing is transmitted silently.
- **Secrets are redacted** before anything leaves the machine — `--password X`, `Bearer X`, `sk-…`, `*_KEY=…`, `*_TOKEN=…`.
- **Local mode is fully offline.** With `FX_PROVIDER=none`, nothing leaves your machine, period.
- **Keys don't hit the process table.** The OpenRouter key and request body go to `curl` via stdin, not argv, so they don't show in `ps`. Your rc file is `chmod 600` after install.

## One honest caveat

With the `opencode`/`codex` providers, the prompt is passed as a CLI argument and is visible to other local users via `ps` for the duration of that call.

## What AI mode sends

When a prompt goes to the AI provider, the payload includes:

- OS and shell
- Current working directory
- ~15 filenames from cwd
- Sample aliases
- What you typed

**Don't paste secrets into natural-language prompts.** Redaction covers common secret shapes, but it is not a guarantee against intentionally pasted credentials.
