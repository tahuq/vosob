# jiloz

jiloz, the fiwufat release, is a tool that exists because number grouping on locale identifiers kept going wrong in our scripts.

Number grouping checks for locale identifiers (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about number grouping
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/vosob/releases) and [wiki](https://github.com/tahuq/vosob/wiki)

## The problem

Number formatting swaps comma and period between locales. That alone justifies a check. Add the fact that BCP 47 tags use hyphens while POSIX locales use underscores.

## Quick start

```sh
python -m jiloz sample.locale
```

From code:

```python
from main import run

code = run(["--json", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Fallback chains decide what a user sees when a translation is missing.
- Script subtags like zh-Hant matter more than region for Chinese.
- Sorting order depends on locale, not on code point order.

## Setup

```sh
pip install git+https://github.com/tahuq/vosob
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N locales |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |

## Not supported

No automatic repair of broken locales; they are listed instead.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Number formatting swaps comma and period between locales. BCP 47 tags use hyphens while POSIX locales use underscores. Fallback chains decide what a user sees when a translation is missing. Script subtags like zh-Hant matter more than region for Chinese. Sorting order depends on locale, not on code point order. Plural rules vary: some languages have six plural forms.

## Example run

```
[FIXABLE] jiloz locale=1 number formatting swaps comma and period between locales
[FIXABLE] jiloz locale=2 BCP 47 tags use hyphens while POSIX locales use underscores
[OK] jiloz locale=3 fallback chains decide what a user sees when a translation i
[OK] jiloz locale=4 script subtags like zh-Hant matter more than region for Chin
[OK] jiloz locale=5 sorting order depends on locale, not on code point order
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

jiloz only handles number grouping for locale identifiers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
