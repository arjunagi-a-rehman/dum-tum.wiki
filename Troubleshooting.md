# Troubleshooting

## Common symptoms

| Symptom | Fix |
| --- | --- |
| Nothing happens in bash | bash 3.2 is too old — `brew install bash`, or use zsh |
| `where is …` runs builtin `where` | update to latest — needs the accept-line hook |
| `…resolving` then timeout | check network/VPN and provider auth; try another `FX_MODEL` |
| Old behavior after update | restart the loaded shell with `exec zsh` or `exec bash` |
| Suggestion appears but Enter does not run it | update with `npx dum-tum@latest`, then restart the shell |
| `opencode`/`claude`/`codex` not found | install the CLI and ensure it is on `PATH`, or choose an API-key provider |

## Quick diagnostic

Run this and include the output in any bug report:

```bash
echo $SHELL; python3 --version; echo $FX_PROVIDER $FX_MODEL
command -v opencode; command -v claude; command -v codex
whence -w command_not_found_handler
```

## bash specifics

macOS ships `/bin/bash` 3.2, which is too old for the Enter-hook. Typo fixing still works via `command_not_found_handler`, but the full experience needs bash 4+:

```bash
brew install bash
```

## Provider issues

- **OpenRouter:** verify `OPENROUTER_API_KEY` is set and the model id in `FX_MODEL` is valid.
- **OpenAI:** verify `OPENAI_API_KEY` and the OpenAI model id.
- **Anthropic:** verify `ANTHROPIC_API_KEY` and the Anthropic model id.
- **Gemini:** verify `GEMINI_API_KEY` or `GOOGLE_API_KEY` and the Gemini model id.
- **opencode / claude / codex:** make sure the CLI works standalone first. dum-tum reuses its authentication.
- **Timeouts:** raise `FX_AI_TIMEOUT` (default 90s) if you're on a slow connection or a slow model.

## Still stuck?

[Open an issue](https://github.com/arjunagi-a-rehman/dum-tum/issues) with the diagnostic output above.
