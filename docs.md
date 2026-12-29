# wucox

wucox handles norway trace for YAML documents with no configuration and no third-party packages.

wucox - norway trace for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/cejal/releases) and [wiki](https://github.com/gomyx/cejal/wiki)

## Motivation

It is easy to assume this is solved. It is not: merge keys (<<) are a 1.1 extension that some 1.2 parsers drop, while the Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Running it

```sh
npx wucox sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- Anchors and aliases can expand exponentially (the billion laughs pattern).
- A document can hold several streams separated by ---.

## Getting it

```sh
npm install github:gomyx/cejal
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N documents |

## Known gaps

Malformed documents are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on YAML documents

Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Anchors and aliases can expand exponentially (the billion laughs pattern). A document can hold several streams separated by ---. Tabs are not allowed for indentation, only spaces.

## Sample output

```
wucox [repair] document #1: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
wucox [note] document #2: the Norway problem: unquoted NO, off and y become booleans u
wucox [pass] document #3: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
wucox [note] document #4: anchors and aliases can expand exponentially (the billion la
wucox [repair] document #5: a document can hold several streams separated by ---
wucox [pass] document #6: tabs are not allowed for indentation, only spaces
wucox [pass] document #7: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
wucox [repair] document #8: the Norway problem: unquoted NO, off and y become booleans u
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

wucox only handles norway trace for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
