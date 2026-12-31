# tuwob

tuwob exists because tzid summary on calendar files kept going wrong in our scripts.

Tzid summary checks for calendar files (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/tuwob/releases) and [wiki](https://github.com/tahuq/tuwob/wiki)

## Quick start

```sh
npx tuwob sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Recurrence rules with time zones expand differently across DST changes. That alone justifies a check. Add the fact that all-day events use DATE values, not midnight date-times.

## Setup

```sh
npm install github:tahuq/tuwob
```

Zero dependencies; requires Node 20 or newer.

## Checks

- UID collisions make clients merge unrelated events.
- Lines longer than 75 octets must be folded.
- Exceptions to a recurrence are stored as separate RECURRENCE-ID events.
- VTIMEZONE blocks can disagree with the current IANA rules.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N events |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original calendar files?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Recurrence rules with time zones expand differently across DST changes. All-day events use DATE values, not midnight date-times. UID collisions make clients merge unrelated events. Lines longer than 75 octets must be folded. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. VTIMEZONE blocks can disagree with the current IANA rules.

## Example run

```
[FIXABLE] tuwob event=1 recurrence rules with time zones expand differently across D
[FIXABLE] tuwob event=2 all-day events use DATE values, not midnight date-times
[WARN] tuwob event=3 UID collisions make clients merge unrelated events
[WARN] tuwob event=4 lines longer than 75 octets must be folded
[FIXABLE] tuwob event=5 exceptions to a recurrence are stored as separate RECURRENCE
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

tuwob only handles tzid summary for calendar files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
