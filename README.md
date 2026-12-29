# korew

Small TypeScript command for fold sort across dates and durations, written so the output can be committed and diffed.

korew - fold sort for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/korew/releases) and [wiki](https://github.com/gomyx/korew/wiki)

## Running it

```sh
npx korew sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: time zone abbreviations like CST are ambiguous across regions. Also, the IANA time zone database changes several times a year.

## Getting it

```sh
npm install github:gomyx/korew
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Epoch timestamps can be seconds, milliseconds or microseconds.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Adding a month to January 31 has no single right answer.
- Leap seconds exist in UTC but most systems ignore them.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N timestamps |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

Time zone abbreviations like CST are ambiguous across regions. The IANA time zone database changes several times a year. Epoch timestamps can be seconds, milliseconds or microseconds. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Adding a month to January 31 has no single right answer. Leap seconds exist in UTC but most systems ignore them.

## Sample output

```
korew [pass] timestamp #1: time zone abbreviations like CST are ambiguous across region
korew [note] timestamp #2: the IANA time zone database changes several times a year
korew [repair] timestamp #3: epoch timestamps can be seconds, milliseconds or microsecond
korew [pass] timestamp #4: ISO 8601 allows week dates and ordinal dates as well as cale
korew [note] timestamp #5: adding a month to January 31 has no single right answer
korew [note] timestamp #6: leap seconds exist in UTC but most systems ignore them
korew [pass] timestamp #7: time zone abbreviations like CST are ambiguous across region
korew [note] timestamp #8: the IANA time zone database changes several times a year
korew [pass] timestamp #9: epoch timestamps can be seconds, milliseconds or microsecond
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
