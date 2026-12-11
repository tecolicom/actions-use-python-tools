## v1.5

- group `pip show -f` output in the log

## v1.4

- use `--break-system-packages` option if pip supports it (PEP 668)
- use sysconfig to get install directories on macOS, because Homebrew
  python is installed under /opt/homebrew on Apple Silicon

## v1.3

- do not use --prefix option with pip command for installation
  not sure work with older versions

## v1.2

- fix for install strategy update introduced in python3.10

## v1.1

- Version 1.1

## v0.5

- use `$GITHUB_OUTPUT`

## v0.4

- install-and-{cache,archive} action takes run script

## v0.3

- Rename parameter "directory" to "path".

## v0

- Version 0 release.
