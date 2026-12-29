# qebol

qebol: point it at your version strings, get a list of leading fix findings, nothing more.

qebol - leading fix for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/cejal/releases) and [wiki](https://github.com/gomyx/cejal/wiki)

## Motivation

The short version: a leading v is common in tags but not part of the semver grammar. Also, pre-release versions sort before the release with the same core version.

## Running it

```sh
npx qebol sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Caret ranges treat 0.x versions differently from 1.x and above.
- Leading zeros in numeric fields are invalid.
- Numeric pre-release identifiers compare numerically, others lexically.
- Build metadata after + is ignored for precedence.

## Getting it

```sh
npm install github:gomyx/cejal
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

A leading v is common in tags but not part of the semver grammar. Pre-release versions sort before the release with the same core version. Caret ranges treat 0.x versions differently from 1.x and above. Leading zeros in numeric fields are invalid. Numeric pre-release identifiers compare numerically, others lexically. Build metadata after + is ignored for precedence.

## Sample output

```
qebol [pass] version #1: a leading v is common in tags but not part of the semver gra
qebol [repair] version #2: pre-release versions sort before the release with the same c
qebol [repair] version #3: caret ranges treat 0.x versions differently from 1.x and abo
qebol [note] version #4: leading zeros in numeric fields are invalid
qebol [repair] version #5: numeric pre-release identifiers compare numerically, others 
qebol [note] version #6: build metadata after + is ignored for precedence
qebol [note] version #7: a leading v is common in tags but not part of the semver gra
qebol [pass] version #8: pre-release versions sort before the release with the same c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

qebol only handles leading fix for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
