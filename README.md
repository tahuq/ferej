# ferej

Use ferej when you want ledger sum on monetary amounts to fail loudly in CI instead of quietly in production.

Ledger sum checks for monetary amounts (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/ferej/releases) and [wiki](https://github.com/tahuq/ferej/wiki)

## Quick start

```sh
python -m ferej sample.money
```

From code:

```python
from main import run

code = run(["--stop", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: currencies have different minor units: JPY has none, KWD has three. Example two: rounding rules (half-even vs half-up) change totals.

## Setup

```sh
pip install git+https://github.com/tahuq/ferej
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Floating-point arithmetic cannot represent most decimal cents exactly.
- Splitting an amount three ways must place the leftover cent somewhere.
- ISO 4217 codes change when currencies are redenominated.
- A symbol like $ is shared by many currencies.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N amounts |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original monetary amounts?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads amounts incrementally, so memory use stays low.


## Reporting issues

Open an issue with the smallest amount that shows the problem.

## Reference

Currencies have different minor units: JPY has none, KWD has three. Rounding rules (half-even vs half-up) change totals. Floating-point arithmetic cannot represent most decimal cents exactly. Splitting an amount three ways must place the leftover cent somewhere. ISO 4217 codes change when currencies are redenominated. A symbol like $ is shared by many currencies.

## Example run

```
[WARN] ferej amount=1 currencies have different minor units: JPY has none, KWD has
[WARN] ferej amount=2 rounding rules (half-even vs half-up) change totals
[OK] ferej amount=3 floating-point arithmetic cannot represent most decimal cent
[OK] ferej amount=4 splitting an amount three ways must place the leftover cent 
[FIXABLE] ferej amount=5 ISO 4217 codes change when currencies are redenominated
[OK] ferej amount=6 a symbol like $ is shared by many currencies
[OK] ferej amount=7 currencies have different minor units: JPY has none, KWD has
[OK] ferej amount=8 rounding rules (half-even vs half-up) change totals
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Fails closed; options open it up. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
