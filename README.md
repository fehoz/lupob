# lupob

This repository holds lupob, a dependency-free Python helper that makes mtu calc on network identifiers predictable.

lupob: compact net utility for mtu calc (python)


## Links

- [Releases](https://github.com/fehoz/lupob/releases) and [wiki](https://github.com/fehoz/lupob/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/lupob
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m lupob input.net
```

Or from code:

```python
from main import run

status = run(["--strict", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N records |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |

## Why

The tool exists because zone identifiers such as %eth0 are part of link-local IPv6 text. A related trap is that private and reserved ranges change slowly but do change (RFC 6890 and successors).

## Edge cases it handles

- 4-byte ASNs can be written as plain integers or in asdot notation.
- Leading zeros in dotted IPv4 are octal to some libraries.
- CIDR blocks with host bits set are accepted by some tools and rejected by others.
- IPv6 addresses have several valid textual forms for the same value.

## FAQ

**What about very large inputs?**
It streams records where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Zone identifiers such as %eth0 are part of link-local IPv6 text. Private and reserved ranges change slowly but do change (RFC 6890 and successors). 4-byte ASNs can be written as plain integers or in asdot notation. Leading zeros in dotted IPv4 are octal to some libraries. CIDR blocks with host bits set are accepted by some tools and rejected by others. IPv6 addresses have several valid textual forms for the same value.

## Example report

```
lupob: record 1: warn - zone identifiers such as %eth0 are part of link-local IPv6 t
lupob: record 2: warn - private and reserved ranges change slowly but do change (RFC
lupob: record 3: ok - 4-byte ASNs can be written as plain integers or in asdot not
lupob: record 4: ok - leading zeros in dotted IPv4 are octal to some libraries
lupob: record 5: warn - CIDR blocks with host bits set are accepted by some tools an
lupob: record 6: ok - IPv6 addresses have several valid textual forms for the same
lupob: record 7: ok - zone identifiers such as %eth0 are part of link-local IPv6 t
lupob: record 8: ok - private and reserved ranges change slowly but do change (RFC
lupob: record 9: fix - 4-byte ASNs can be written as plain integers or in asdot not
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Defaults are strict; flags relax them. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
