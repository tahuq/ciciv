# ciciv

Use ciciv when you want global trace on INI and config files to fail loudly in CI instead of quietly in production.

Global trace checks for INI and config files (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about global trace
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/ciciv/releases) and [wiki](https://github.com/tahuq/ciciv/wiki)

## The problem

What goes wrong in practice: repeated keys either override, append or raise, depending on the library; and separately, inline comments after a value are part of the value for some parsers.

## Setup

```sh
pip install git+https://github.com/tahuq/ciciv
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m ciciv sample.ini
```

From code:

```python
from main import run

code = run(["--json", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N settings |
| `--apply` | write fixes to a new file |

## Checks

- Section names may or may not be case-sensitive.
- Line continuation with leading whitespace is a Python configparser feature.
- There is no INI standard; every parser picks its own comment and escape rules.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads settings incrementally, so memory use stays low.

**Does it touch the original INI and config files?**
Never. Fixes, if requested, go to a new file.

**CI friendly?**
Yes; exit status plus optional JSON.


## Not supported

No automatic repair of broken settings; they are listed instead.

## Reporting issues

Open an issue with the smallest setting that shows the problem.

## Reference

Repeated keys either override, append or raise, depending on the library. Inline comments after a value are part of the value for some parsers. Section names may or may not be case-sensitive. Line continuation with leading whitespace is a Python configparser feature. There is no INI standard; every parser picks its own comment and escape rules. Keys outside any section are accepted by some parsers and rejected by others.

## Example run

```
[WARN] ciciv setting=1 repeated keys either override, append or raise, depending on
[FIXABLE] ciciv setting=2 inline comments after a value are part of the value for some
[OK] ciciv setting=3 section names may or may not be case-sensitive
[FIXABLE] ciciv setting=4 line continuation with leading whitespace is a Python config
[WARN] ciciv setting=5 there is no INI standard; every parser picks its own comment
[FIXABLE] ciciv setting=6 keys outside any section are accepted by some parsers and re
[OK] ciciv setting=7 repeated keys either override, append or raise, depending on
[FIXABLE] ciciv setting=8 inline comments after a value are part of the value for some
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Everything is a command-line option. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
