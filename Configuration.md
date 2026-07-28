# Configuration

dum-tum is configured with environment variables, typically set in your `~/.zshrc` or `~/.bashrc` by the installer.

## Variables

| Variable | Default | Purpose |
| --- | --- | --- |
| `FX_PROVIDER` | `openrouter` | `openrouter` · `opencode` · `codex` · `none` |
| `FX_MODEL` | provider default | model id |
| `FX_VARIANT` | model default | reasoning effort (`low`/`medium`/`high`) |
| `FX_AI_TIMEOUT` | `90` | seconds before a CLI backend call is killed |
| `FX_AI_ON_FAIL` | `1` | ask AI to fix failed `go`/`git`/`npm`/`docker` commands |
| `OPENROUTER_API_KEY` | — | required only for OpenRouter |
| `FIXIT_HOME` | `~/.local/share/fixit` | install directory |

## Examples

Use opencode (no API key needed — uses your existing opencode login):

```bash
export FX_PROVIDER="opencode"
export FX_MODEL="anthropic/claude-sonnet-4"
```

Use OpenRouter with your own key:

```bash
export FX_PROVIDER="openrouter"
export OPENROUTER_API_KEY="sk-or-v1-..."
```

Fully offline, typo fixing only:

```bash
export FX_PROVIDER="none"
```

## Providers

| Provider | Needs a key? | Notes |
| --- | --- | --- |
| `opencode` | No (uses opencode's auth) | prompt is visible in `ps` during the call |
| `codex` | No (uses codex's auth) | prompt is visible in `ps` during the call |
| `openrouter` | Yes | key goes to curl via stdin, never argv |
| `none` | No | disables AI entirely; local fuzzy matching only |
