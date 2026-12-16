# cohow

This repository holds cohow, a dependency-free Python helper that makes grapheme count on text strings predictable.

cohow: compact text utility for grapheme count (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about grapheme count
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/cohow/releases) and [wiki](https://github.com/fehoz/cohow/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/cohow
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m cohow input.txt
```

Or from code:

```python
from main import run

status = run(["--strict", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: a similarity ratio needs a stated denominator to be comparable, and grapheme clusters, not code points, are what users see as characters.

## Edge cases it handles

- Whitespace includes more than space and tab in Unicode.
- Unicode normalization (NFC vs NFD) changes byte-level comparisons.
- Case folding is not the same as lowercasing for some scripts.
- The longest common subsequence is quadratic in time without pruning.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams strings where the format allows, so memory stays roughly flat.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

A similarity ratio needs a stated denominator to be comparable. Grapheme clusters, not code points, are what users see as characters. Whitespace includes more than space and tab in Unicode. Unicode normalization (NFC vs NFD) changes byte-level comparisons. Case folding is not the same as lowercasing for some scripts. The longest common subsequence is quadratic in time without pruning.

## Example report

```
cohow: string 1: fix - a similarity ratio needs a stated denominator to be comparab
cohow: string 2: ok - grapheme clusters, not code points, are what users see as ch
cohow: string 3: warn - whitespace includes more than space and tab in Unicode
cohow: string 4: fix - Unicode normalization (NFC vs NFD) changes byte-level compar
cohow: string 5: warn - case folding is not the same as lowercasing for some scripts
cohow: string 6: ok - the longest common subsequence is quadratic in time without 
cohow: string 7: warn - a similarity ratio needs a stated denominator to be comparab
cohow: string 8: fix - grapheme clusters, not code points, are what users see as ch
cohow: string 9: warn - whitespace includes more than space and tab in Unicode
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
