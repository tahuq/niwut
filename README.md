# niwut

niwut exists because first weekday on locale identifiers kept going wrong in our scripts.

First weekday checks for locale identifiers (python, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Setup

```sh
pip install git+https://github.com/tahuq/niwut
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m niwut sample.locale
```

From code:

```python
from main import run

code = run(["--stop", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N locales |

## The problem

What goes wrong in practice: fallback chains decide what a user sees when a translation is missing; and separately, number formatting swaps comma and period between locales.

## Checks

- Plural rules vary: some languages have six plural forms.
- BCP 47 tags use hyphens while POSIX locales use underscores.
- Script subtags like zh-Hant matter more than region for Chinese.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads locales incrementally, so memory use stays low.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Fallback chains decide what a user sees when a translation is missing. Number formatting swaps comma and period between locales. Plural rules vary: some languages have six plural forms. BCP 47 tags use hyphens while POSIX locales use underscores. Script subtags like zh-Hant matter more than region for Chinese. Sorting order depends on locale, not on code point order.

## Example run

```
[FIXABLE] niwut locale=1 fallback chains decide what a user sees when a translation i
[OK] niwut locale=2 number formatting swaps comma and period between locales
[FIXABLE] niwut locale=3 plural rules vary: some languages have six plural forms
[WARN] niwut locale=4 BCP 47 tags use hyphens while POSIX locales use underscores
[FIXABLE] niwut locale=5 script subtags like zh-Hant matter more than region for Chin
[FIXABLE] niwut locale=6 sorting order depends on locale, not on code point order
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Unclear input is flagged rather than interpreted. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
