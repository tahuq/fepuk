# fepuk

Month end date checker tool: fepuk finds schedules and code that will behave oddly on the 29th, 30th or 31st.

fepuk, a Kotlin program that audits recurring dates

## Library of notes

- USAGE.md covers commands and return values
- DESIGN.md explains how risk is ranked
- FAQ.md on short months
- CHANGELOG.md, version by version
- EXAMPLES.md pairs schedule files with audits
- jar downloads and a wiki belong to the project

## Where the trouble lies

A subscription opened on 31 October is billed on the 30th in November if the code clamps, and many implementations then keep billing on the 30th for ever, having forgotten the anchor. Others roll into the next month and skip one entirely.

## Invocation

```sh
fepuk audit renewals.csv
```

From Kotlin:

```kotlin
val anchor = Anchor.of(dayOfMonth = 31)
val plan = Lunop.project(anchor, months = 14, policy = Policy.CLAMP)
plan.drifted().forEach(::println)
```

The exit value is 0 with nothing at risk, 8 when rows are at risk, 9 when the input cannot be decoded.

## Cases it catches

- Stepping back one month from 31 March lands on the last day of February.
- A birthday on 29 February needs a stated rule for ordinary years.
- Adding one month and then subtracting it does not always return the start.
- Quarterly jobs pinned to day 31 run only twice a year in naive cron entries.

## Obtaining it

```sh
./gradlew shadowJar
```

A Java 21 runtime executes the resulting single jar.

## Switches

| Switch | Result |
|---|---|
| `--policy clamp` | keep the anchor and use the last day when needed |
| `--horizon 24` | months to project forward |
| `--column starts_on` | which field holds the date |
| `--ics` | emit the projected dates as calendar entries |

## Missing pieces

Business day adjustment and public holidays are not modelled.

## Joining in

Describe the contract wording you have to honour; policies come from real agreements.

## Notes on calendar arithmetic

February has 28 days in most years and 29 in leap years, with the century exception at 2100. Seven months of the year reach a 31st. "End of month" and "day 30" are different intentions that look identical in April. Storing the original anchor alongside the next due date prevents slow drift. Spreadsheet functions such as EDATE clamp, while some programming libraries overflow.

## Sample audit

```
row 14   anchor 31   clamp      7 of 12 months shortened
row 22   anchor 29   warn       February needs a rule
row 31   anchor 30   drifted    now 28, was 30
row 40   anchor 15   safe
3 of 4 rows need a decision
```

## Verification

Projections across a full 400 year cycle are compared against an independent day counting routine written for that purpose.

## Decisions

The policy must be named explicitly; there is no default, since choosing one silently is the bug being hunted. Dates are treated as plain calendar values without clock times. Rows print in file order with the riskiest summarised at the end.

## Versions

- 0.9: calendar export.
- 0.8: horizon switch.
