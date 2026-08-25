# Development

## Repo layout

| Path | Role |
| --- | --- |
| `src/fixit.zsh` · `src/fixit.bash` | shell adapters (hooks) |
| `src/fixit-common.sh` | shared fuzzy + AI core |
| `src/fixit-ai.py` | AI payload/extract helper |
| `install.sh` | macOS + Linux installer |
| `bin/dum-tum.js` | `npx` entrypoint |
| `tests/test_shell_interactive.py` | PTY-level zsh and Bash confirmation tests |
| `tests/` | full suite via `bash tests/run-tests.sh` |

## Running tests

```bash
bash tests/run-tests.sh
```

Must end with `All tests passed`. The suite currently includes 75 Python and interactive tests, 44 shared shell tests, syntax checks, and shellcheck. Run it before opening a PR.

Interactive tests execute whichever supported shell is available. On macOS, test Bash 5 in clean Linux with:

```bash
docker run --rm \
  -v "$PWD:/repo:ro" \
  -w /repo \
  python:3.12-slim \
  python -m unittest \
  tests.test_shell_interactive.InteractiveAdapterTest.test_bash_confirmation_flow -v
```

## Naming note

The user-facing name is **dum-tum** everywhere (npm package, bin, docs); `fixit` still appears internally in filenames (`src/fixit-*`) and env vars (`FIXIT_HOME`). Don't rename those without a dedicated migration.

## Conventions

- Commits: conventional style (`fix:`, `feat:`, `test:`, `chore:`, `docs:`), merged via PRs.
- Never commit secrets; provider keys and request bodies must stay out of process arguments.
- No code comments unless asked.

## Releasing

See [RELEASING.md](https://github.com/arjunagi-a-rehman/dum-tum/blob/main/RELEASING.md). Short version:

1. Run host and Linux Bash confirmation tests
2. Bump `package.json` version
3. Verify `npm pack --dry-run`
4. Tag `vX.Y.Z`
5. `npm publish --access public`
6. `gh release create`
7. Verify npm `latest`, `gitHead`, checksum, and the GitHub release

Key facts:

- `npx dum-tum` = npm release (latest dist-tag). `npx github:...` = main HEAD, not a release.
- npm versions are immutable; never retag/reuse a published version.
- Check tarball contents with `npm pack --dry-run` before publishing.
