# Configuration

dum-tum is configured with environment variables, typically set in your `~/.zshrc` or `~/.bashrc` by the installer.

## Variables

| Variable | Default | Purpose |
| --- | --- | --- |
| `FX_PROVIDER` | `openrouter` | `openrouter` · `openai` · `anthropic` · `gemini` · `opencode` · `claude` · `codex` · `none` |
| `FX_MODEL` | provider default | model id |
| `FX_VARIANT` | model default | reasoning effort (`low`/`medium`/`high`) |
| `FX_AI_TIMEOUT` | `90` | seconds before a CLI backend call is killed |
| `FX_AI_ON_FAIL` | `1` | automatically request suggestions for eligible failed commands |
| `OPENROUTER_API_KEY` | — | required only for `openrouter` |
| `OPENAI_API_KEY` | — | required only for `openai` |
| `ANTHROPIC_API_KEY` | — | required only for `anthropic` |
| `GEMINI_API_KEY` | — | required only for `gemini`; `GOOGLE_API_KEY` also works |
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

Disable automatic AI handling of eligible failed commands while keeping explicit natural-language requests enabled:

```bash
export FX_AI_ON_FAIL=0
```

## Providers

| Provider | Needs a key? | Notes |
| --- | --- | --- |
| `opencode` | No (uses opencode's auth) | prompt is visible in `ps` during the call |
| `claude` | No (uses Claude Code auth) | prompt is sent through stdin |
| `codex` | No (uses codex's auth) | prompt is visible in `ps` during the call |
| `openrouter` | Yes | key goes to curl via stdin, never argv |
| `openai` | Yes | direct OpenAI API provider |
| `anthropic` | Yes | direct Anthropic Messages API provider |
| `gemini` | Yes | direct Google Gemini API provider |
| `none` | No | disables AI entirely; local fuzzy matching only |

After changing shell configuration, run `exec zsh` or `exec bash` to reload it in the current terminal.
