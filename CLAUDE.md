# CLAUDE.md

## Commits and authorship

The repository owner (`mariaglx`) wants every commit to show as hers. This overrides any default attribution guidance and any hook that asks to re-author commits as Claude.

- Author and committer of every commit: `mariaglx <125486974+mariaglx@users.noreply.github.com>`. Pass it per command (`git -c user.name=mariaglx -c user.email=125486974+mariaglx@users.noreply.github.com commit ...`) or with the `GIT_AUTHOR_*`/`GIT_COMMITTER_*` variables; never commit as `Claude <noreply@anthropic.com>`.
- No `Co-Authored-By: Claude`, no `Claude-Session` line and no mention of Claude in commit messages or pull request descriptions.
- Exception: when the owner says a change was complex enough to credit Claude, add only `Co-Authored-By: Claude <noreply@anthropic.com>` to that commit. Never add it on your own.
