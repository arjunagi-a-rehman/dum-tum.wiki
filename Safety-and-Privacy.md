# Safety & Privacy

This tool runs things in your shell. That deserves a straight answer about what it will and won't do.

## Guarantees

- **Only read-only commands auto-run.** `ls`, `cat`, `pwd` and friends. Everything else asks.
- **AI output never auto-runs.** Ever. It always waits for Enter.
- **Failed-command AI can be disabled.** Eligible failed `git`/`npm`/`docker` and similar commands are sent automatically when AI is configured and `FX_AI_ON_FAIL=1`. Set `FX_AI_ON_FAIL=0` to disable this path.
- **Secrets are redacted** before anything leaves the machine — `--password X`, `Bearer X`, `sk-…`, `*_KEY=…`, `*_TOKEN=…`.
- **Local mode is fully offline.** With `FX_PROVIDER=none`, nothing leaves your machine, period.
- **Keys don't hit the process table.** API keys and HTTP request bodies are passed to curl through stdin or files rather than command arguments. Your rc file is `chmod 600` after install.

## One honest caveat

With the `opencode`/`codex` providers, the prompt is passed as a CLI argument and is visible to other local users via `ps` for the duration of that call. The `claude` provider sends the prompt through stdin.

## What AI mode sends

When a prompt goes to the AI provider, the payload includes:

- OS and shell
- Current working directory
- The first 20 entries from `ls -al`
- Detected package scripts or Make targets
- Up to 30 aliases
- The task or failed input

Known secret patterns are redacted, but filenames, aliases, and command arguments can still be sensitive. **Don't put secrets in natural-language prompts, filenames, aliases, or failed commands.**

## Reporting security issues

Use [GitHub private vulnerability reporting](https://github.com/arjunagi-a-rehman/dum-tum/security/advisories/new). Do not include live credentials in a report. See the repository [security policy](https://github.com/arjunagi-a-rehman/dum-tum/blob/main/SECURITY.md) for details.
