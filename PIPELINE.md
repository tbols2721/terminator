# Terminator fork pipeline and maintenance

Repository: independent fork of
[gnome-terminator/terminator](https://github.com/gnome-terminator/terminator).
Default branch: `master`. Reviewed baseline:
`bbbd0067bc302d8215397e1ade74c850461c8a4e` (APP_VERSION 2.1.6).
Preserve upstream source, license, credits and application behavior.

## Architecture and compatibility

- [terminator](terminator) is the frontend launcher; [remotinator](remotinator)
  invokes the existing local IPC interface.
- [terminatorlib](terminatorlib/) contains GTK and VTE terminal/window layout,
  split panes, tabs, terminal configuration, plugins, shortcuts, IPC,
  preferences and translation code.
- [data](data/), [po](po/) and [doc](doc/) contain desktop resources,
  localizations and documentation. The [tests](tests/) directory holds test
  coverage; [setup.py](setup.py) and [MANIFEST.in](MANIFEST.in) package the
  project and its resources.

Preserve GTK/VTE compatibility, terminal input and environment, configuration
profiles, layout restoration, keybindings, and child-process lifetime.
Do not test against a user's live terminal session, install into the system
or change their config. Read [AGENTS.md](AGENTS.md),
[INSTALL.md](INSTALL.md), [README.md](README.md) and
[COPYING](COPYING) first.

## Build and tests

The existing installation guide describes available distribution packages and
source installation. For development use a disposable supported Linux
environment with Python, GTK3, VTE 2.91, GObject introspection, Cairo, Keybinder,
psutil, gettext, intltool, DBus development support, pytest and Xvfb.
The installed system terminal should remain untouched.

The actual hosted CI commands below can also be used in a compatible local
isolated environment, using the distribution's pytest command:

```sh
python -m compileall -f terminatorlib/ tests/ remotinator terminator
xvfb-run -a pytest-3
```

The source launcher supports `python3 terminator --help`.
`python3 setup.py build` builds source packaging files. Installation and
uninstallation are separate user-approved procedures in INSTALL.md;
do not use them for a documentation test.

For terminal changes, verify application launch, splitting/closing panes,
tab focus, UTF-8 input, layout save/restore, keyboard shortcuts and
shutdown behavior in an isolated GTK/Xvfb session. Verify actual native
platform and dependency versions before claiming compatibility. Syntax
compilation alone is not a GTK UI test.

## Actual GitHub Actions configuration

[.github/workflows/python.yml](.github/workflows/python.yml) defines one
workflow, Python, on push or PR to master. The job uses Ubuntu 22.04 and
Python 3.10, installs documented native dependencies via apt, compiles the
scripts, and runs the pytest suite under Xvfb. The workflow references
versioned `actions/checkout@v4` and `actions/setup-python@v1`, rather than
immutable commit pins. This is an inherited CI contract, not an audit of
all dependency versions.

No existing automatic release publisher, secret scan job or deployment job
is declared by the workflow. At baseline review the fork's workflow history
did not show a recorded successful run. Check the actual current PR's
workflow status; do not manufacture a green result where hosted CI does not
run. No credential-bearing service is required by these workflow steps.

## Release and maintenance

[RELEASE.md](RELEASE.md) describes the **upstream manual** version/changelog,
translation, contributor attribution, signed tag, archive and detached
signature procedure. Its historical version examples are not instructions to
change this fork's current version. A new fork release, signing key,
distribution publication or translation service action requires separate
authorization. No such step runs for docs PRs.

Default branch safety and immutable version-tag rules are active on the fork.
Review a small branch, compare against the exact upstream base, and preserve
history with ordinary merges. Do not force-push, retarget existing release
tags, overwrite the system package or send upstream PRs without approval.
No named required status context was configured at this review baseline.
If future hosted checks run and are stable, enforce their exact names
through the normal protected-branch process.

## Security and credentials

The current workflow does not reference explicit repository secret names.
It has the normal GitHub Actions token available to the runner; do not add
publishing credentials for local build/test. The manual upstream release
guide describes a local GPG signing key; neither the key nor a personal
configuration belongs in Git or CI logs.

Terminator runs local shell processes and uses GUI/IPC facilities. Use only
synthetic shell input and disposable user profiles when verifying changes.
Do not copy live terminal contents, process logs, shell history, personal
keyboard shortcuts or configuration into reviews. Preserve upstream license
and attribution and use the maintainer's appropriate private channel for
validated security issues rather than expose sensitive details publicly.
