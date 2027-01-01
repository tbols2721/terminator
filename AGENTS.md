# Agent instructions: Terminator

## Scope
- This repository is a fork of [gnome-terminator/terminator](https://github.com/gnome-terminator/terminator); the fork default branch is master.
- Keep upstream code and fork-specific commits intact. Compare upstream before changes; do not force-push, rewrite history, change release tags, or open upstream PRs without approval.
- Work in a separate branch or checkout. Keep changes narrowly scoped, review the diff, and record exact checks and limitations before merging.

## Development and validation
- Read README.md, INSTALL.md and existing project conventions. Preserve GTK/VTE compatibility and upstream terminal behavior.
- Use the Python and GTK dependencies documented in .github/workflows/python.yml. Compile checks: python -m compileall -f terminatorlib/ tests/ remotinator terminator.
- Run xvfb-run -a pytest-3 (or the distribution's pytest command) in a disposable environment. Test GTK changes without touching a live user session.
- Never change the user's profiles, keyboard shortcuts, configuration or shell sessions during development. Do not install the fork in place of the system terminal without approval.

## Security
- Keep secrets, local settings, logs and personal data out of Git. Do not expose credentials in logs or fixtures.
- Do not run live provider calls, install globally, or change system or account settings as part of automated tests.
