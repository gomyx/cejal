# cojud

cojud is a TypeScript utility that inspects version strings for caret map issues and returns a precise exit code.

cojud - caret map for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/cejal/releases) and [wiki](https://github.com/gomyx/cejal/wiki)

## Motivation

The short version: a leading v is common in tags but not part of the semver grammar. Also, caret ranges treat 0.x versions differently from 1.x and above.

## Running it

```sh
npx cojud sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Build metadata after + is ignored for precedence.
- Pre-release versions sort before the release with the same core version.
- Leading zeros in numeric fields are invalid.

## Getting it

```sh
npm install github:gomyx/cejal
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N versions |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

A leading v is common in tags but not part of the semver grammar. Caret ranges treat 0.x versions differently from 1.x and above. Build metadata after + is ignored for precedence. Pre-release versions sort before the release with the same core version. Leading zeros in numeric fields are invalid. Numeric pre-release identifiers compare numerically, others lexically.

## Sample output

```
cojud [repair] version #1: a leading v is common in tags but not part of the semver gra
cojud [pass] version #2: caret ranges treat 0.x versions differently from 1.x and abo
cojud [note] version #3: build metadata after + is ignored for precedence
cojud [note] version #4: pre-release versions sort before the release with the same c
cojud [note] version #5: leading zeros in numeric fields are invalid
cojud [note] version #6: numeric pre-release identifiers compare numerically, others 
cojud [repair] version #7: a leading v is common in tags but not part of the semver gra
cojud [pass] version #8: caret ranges treat 0.x versions differently from 1.x and abo
cojud [pass] version #9: build metadata after + is ignored for precedence
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

cojud only handles caret map for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
