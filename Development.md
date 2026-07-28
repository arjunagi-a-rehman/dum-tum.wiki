# Development

## Repo layout

| Path | Role |
| --- | --- |
| `src/fixit.zsh` · `src/fixit.bash` | shell adapters (hooks) |
| `src/fixit-common.sh` | shared fuzzy + AI core |
| `src/fixit-ai.py` | AI payload/extract helper |
| `install.sh` | macOS + Linux installer |
| `bin/dum-tum.js` | `npx` entrypoint |
| `tests/` | `bash tests/run-tests.sh` |

## Running tests

```bash
bash tests/run-tests.sh
```

Must end with "All tests passed" (44 tests + shellcheck). shellcheck must be clean. Run this before opening a PR.

## Naming note

The user-facing name is **dum-tum** everywhere (npm package, bin, docs); `fixit` still appears internally in filenames (`src/fixit-*`) and env vars (`FIXIT_HOME`). Don't rename those without a dedicated migration.

## Conventions

- Commits: conventional style (`fix:`, `feat:`, `test:`, `chore:`, `docs:`), merged via PRs.
- Never commit secrets; OpenRouter keys go to curl via stdin, not argv.
- No code comments unless asked.

## Releasing

See [RELEASING.md](https://github.com/arjunagi-a-rehman/dum-tum/blob/main/RELEASING.md). Short version:

1. Bump `package.json` version
2. Tag `vX.Y.Z`
3. `npm publish --access public`
4. `gh release create`

Key facts:

- `npx dum-tum` = npm release (latest dist-tag). `npx github:...` = main HEAD, not a release.
- npm versions are immutable; never retag/reuse a published version.
- Check tarball contents with `npm pack --dry-run` before publishing.
