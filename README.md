# fepuk

fepuk validates calendar files for recurrence map and reports problems in a stable, sortable format.

Recurrence map checks for calendar files (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about recurrence map
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/fepuk/releases) and [wiki](https://github.com/tahuq/fepuk/wiki)

## Quick start

```sh
npx fepuk sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: lines longer than 75 octets must be folded. Example two: UID collisions make clients merge unrelated events.

## Setup

```sh
npm install github:tahuq/fepuk
```

Zero dependencies; requires Node 20 or newer.

## Checks

- Recurrence rules with time zones expand differently across DST changes.
- All-day events use DATE values, not midnight date-times.
- VTIMEZONE blocks can disagree with the current IANA rules.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |

## Not supported

No automatic repair of broken events; they are listed instead.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads events incrementally, so memory use stays low.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Lines longer than 75 octets must be folded. UID collisions make clients merge unrelated events. Recurrence rules with time zones expand differently across DST changes. All-day events use DATE values, not midnight date-times. VTIMEZONE blocks can disagree with the current IANA rules. Exceptions to a recurrence are stored as separate RECURRENCE-ID events.

## Example run

```
[FIXABLE] fepuk event=1 lines longer than 75 octets must be folded
[OK] fepuk event=2 UID collisions make clients merge unrelated events
[FIXABLE] fepuk event=3 recurrence rules with time zones expand differently across D
[FIXABLE] fepuk event=4 all-day events use DATE values, not midnight date-times
[WARN] fepuk event=5 VTIMEZONE blocks can disagree with the current IANA rules
[FIXABLE] fepuk event=6 exceptions to a recurrence are stored as separate RECURRENCE
[OK] fepuk event=7 lines longer than 75 octets must be folded
[FIXABLE] fepuk event=8 UID collisions make clients merge unrelated events
[OK] fepuk event=9 recurrence rules with time zones expand differently across D
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Everything is a command-line option. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
