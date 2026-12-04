# cebob

I wrote cebob after the third time aaaa pair in DNS records broke a release; it is one TypeScript file.

cebob - aaaa pair for DNS records, in TypeScript


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about aaaa pair
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/cebob/releases) and [wiki](https://github.com/gomyx/cebob/wiki)

## Motivation

The short version: wildcard records do not match names that exist with other types. Also, TXT records longer than 255 bytes are split into several strings.

## Getting it

```sh
npm install github:gomyx/cebob
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx cebob sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N records |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## What it catches

- SPF allows at most 10 DNS lookups during evaluation.
- A CNAME cannot coexist with other records at the same name.
- Trailing dots make a name absolute; without one it may be completed with a search domain.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.


## Known gaps

Malformed records are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

Wildcard records do not match names that exist with other types. TXT records longer than 255 bytes are split into several strings. SPF allows at most 10 DNS lookups during evaluation. A CNAME cannot coexist with other records at the same name. Trailing dots make a name absolute; without one it may be completed with a search domain. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Sample output

```
cebob [repair] record #1: wildcard records do not match names that exist with other ty
cebob [pass] record #2: TXT records longer than 255 bytes are split into several str
cebob [pass] record #3: SPF allows at most 10 DNS lookups during evaluation
cebob [pass] record #4: a CNAME cannot coexist with other records at the same name
cebob [pass] record #5: trailing dots make a name absolute; without one it may be co
cebob [repair] record #6: TTLs are cached by resolvers, so lowering one takes effect o
cebob [note] record #7: wildcard records do not match names that exist with other ty
cebob [repair] record #8: TXT records longer than 255 bytes are split into several str
cebob [note] record #9: SPF allows at most 10 DNS lookups during evaluation
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
