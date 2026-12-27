# blood-recurrence

A [Blood](https://github.com/anomalyco/blood) library and CLI that parses iCalendar (RFC 5545) RRULE recurrence rules and lists their occurrence dates. "Every second Tuesday", "the last Friday of the month", and "the fourth Thursday of November" become a list of dates.

It is a library first, made to be called from other Blood code. `recur` is a small command-line front end to it. It makes no network calls, sends no analytics, and needs no account.

> **Blood is pre-alpha.** The language, standard library, and toolchain change between releases with no backward compatibility before 1.0. This library is built and tested with **Blood 0.0.24**, the version pinned in `workspace.blood`.

## Build

You need Blood 0.0.24 and Clang 16 or newer (for native builds and tests).

```sh
curl -fsSLO https://raw.githubusercontent.com/anomalyco/blood/v0.0.24/tools/install/install.sh
sh install.sh --version 0.0.24
export PATH="$HOME/.blood/bin:$PATH"

blood pkg fetch
blood check
blood test
blood build recurrence_cli.main -o recur
```

`workspace.blood` pins `toolchain: "0.0.24"`. A different installed Blood version switches to the pin or asks to download it. Set `BLOOD_TOOLCHAIN=X.Y.Z` to override the pin.

The repository is a Blood workspace with two packages:

- `recurrence/`: the library (namespace `recurrence`), with no host capabilities (`caps: []`).
- `cli/`: the `recur` command (namespace `recurrence_cli`), which only reads its arguments and writes to stdout and stderr.

## CLI

```sh
$ ./recur "FREQ=WEEKLY;INTERVAL=2;BYDAY=TU" --start 2026-01-06 --count 5
2026-01-06
2026-01-20
2026-02-03
2026-02-17
2026-03-03

$ ./recur "FREQ=MONTHLY;BYDAY=-1FR" --start 2026-01-01 --until 2026-12-31 --json
{"rule":"FREQ=MONTHLY;BYDAY=-1FR","start":"2026-01-01","count":12,"occurrences":["2026-01-30","2026-02-27","2026-03-27","2026-04-24","2026-05-29","2026-06-26","2026-07-31","2026-08-28","2026-09-25","2026-10-30","2026-11-27","2026-12-25"]}

$ ./recur "RRULE:FREQ=DAILY;BYHOUR=9,17;BYMINUTE=30" --start 2026-01-01T00:00:00 --count 3
2026-01-01T09:30:00
2026-01-01T17:30:00
2026-01-02T09:30:00

$ ./recur "FREQ=WEEKLY;BYDAY=TU" --start 2026-01-06
recur: the rule has no COUNT or UNTIL, so give a maximum count or an end date
Try 'recur --help' for usage.
$ echo $?
2
```

Options:

| Option | Meaning |
|---|---|
| `--start DATE` | The first date (DTSTART). Required. |
| `--count N` | List at most N dates (1 to 100000). |
| `--until DATE` | List nothing after DATE. A date with no time includes that whole day. |
| `--after DATE` | List only dates strictly after DATE, such as "the next runs after now". |
| `--exdate DATES` | Leave out these dates (EXDATE). A comma list; repeatable. |
| `--rdate DATES` | Add these dates (RDATE). A comma list; repeatable. |
| `--json` | Print JSON. Errors print `{"error":{"kind":...,"message":...}}`. |
| `-h`, `--help` | Print help. |
| `--version` | Print the version. |

Dates are `2026-01-06`, `20260106`, `2026-01-06T09:30:00`, `2026-01-06T09:30`, or `20260106T093000`. The exit status is 0 on success and 2 on a bad rule, date, or option.

## Library

Add the library package to another Blood project. There are no release tags yet, so pin a commit:

```sh
blood pkg add github:coreyhaines31/blood-recurrence@<commit-sha> --path recurrence
```

Then:

```blood
namespace myapp

pub fn next_meetings() -> Vec<str> fails { recurrence.Error } {
    let rule = recurrence.parse("FREQ=MONTHLY;BYDAY=2TU")?
    let start = recurrence.parse_date_time("2026-01-01T18:00:00", "start")?.value
    let dates = recurrence.occurrences(rule, start, recurrence.Options { max: .Some(3) })?
    let out: Vec<str> = []
    for d in dates {
        out.push(d.format())
    }
    out
}

// One call that parses both strings:
pub fn last_fridays() -> Vec<recurrence.DateTime> fails { recurrence.Error } {
    let end = recurrence.parse_date_time("2026-12-31", "end")?.value
    recurrence.expand("FREQ=MONTHLY;BYDAY=-1FR", "2026-01-01", recurrence.Options { end: .Some(end) })?
}
```

The main API:

| Item | What it does |
|---|---|
| `recurrence.parse(text) -> Rule` | Parses an RRULE value, with or without `RRULE:`. |
| `Rule.format() -> str` | Prints the rule in canonical form. |
| `recurrence.parse_date_time(text, what) -> Parsed` | Parses a date or date-time; `.value` is the `DateTime`, `.utc` says whether it ended in `Z`. |
| `recurrence.occurrences(rule, start, Options) -> Vec<DateTime>` | Lists occurrences in order. |
| `recurrence.expand(rule_text, start_text, Options)` | `parse`, `parse_date_time`, and `occurrences` in one call. |
| `Options { max, end, after, exdates, rdates, scan_limit }` | Limits, EXDATE, and RDATE. All optional. |
| `DateTime { year, month, day, hour, minute, second, has_time }` | A local date or date-time; `.format()` gives ISO 8601 text, `.format_basic()` RFC 5545 text. |
| `recurrence.Error { kind, message }` | The one failure type. `kind` is `Invalid`, `Unsupported`, `MissingLimit`, `TooMany`, or `ScanLimit`. |

Calendar helpers are public too: `is_leap_year`, `days_in_month`, `days_in_year`, `day_of_year`, `weekday`, `day_number`, and `date_of_day_number`.

## What v1 supports

All RFC 5545 RRULE parts: `FREQ` (SECONDLY to YEARLY), `INTERVAL`, `COUNT`, `UNTIL`, `BYSECOND`, `BYMINUTE`, `BYHOUR`, `BYDAY` (with ordinals such as `2TU` and `-1FR`), `BYMONTHDAY` (including negative days), `BYYEARDAY`, `BYWEEKNO`, `BYMONTH`, `BYSETPOS`, and `WKST`.

Behavior worth knowing:

- **Limits are required.** A call needs the rule's COUNT or UNTIL, a maximum count, or an end date. Otherwise it fails with `MissingLimit`. One call returns at most 100,000 occurrences (`TooMany` past that), and it gives up with `ScanLimit` after scanning 5,000,000 periods (a period is one year, month, week, day, hour, minute, or second, by FREQ). Expansion stops after year 9999.
- **Month ends and leap days.** Monthly on the 31st skips months without a 31st, and yearly on February 29 lands only in leap years, as RFC 5545 says. Invalid dates are skipped, never moved to a nearby day.
- **DTSTART is listed only when it matches the rule**, as python-dateutil and most calendar libraries do. RFC 5545 leaves a start that does not match the rule undefined.
- **COUNT counts the rule's own occurrences.** The caller's maximum count applies to the final list after EXDATE and RDATE.
- **EXDATE and RDATE are included** as options. A date-only EXDATE removes every occurrence on that day. RDATE values before the start or past the limits are left out.
- **UNTIL and end dates are inclusive.** A date with no time includes the whole day.
- **Rules are strict.** Unknown parts, repeated parts, out-of-range values, and combinations RFC 5545 forbids (COUNT with UNTIL, BYWEEKNO outside YEARLY, BYMONTHDAY with WEEKLY, BYYEARDAY with DAILY, WEEKLY, or MONTHLY, ordinal BYDAY outside MONTHLY and YEARLY, BYSETPOS alone) fail with `Invalid`.

## Limits of v1

- **No time zones.** Everything is local "floating" time. `TZID` is not supported. A `Z` on UNTIL is accepted and compared as the same clock time as the start, with no conversion. A `Z` on the start is refused. There are no daylight saving time adjustments.
- **Only the RRULE value.** It does not parse whole iCalendar files, `VEVENT`s, or `DTSTART:`, `EXDATE:`, and `RDATE:` property lines. Pass those values through the API or CLI options instead. `EXRULE` (deprecated in RFC 5545) is not supported.
- **Refused as unsupported:** `RSCALE` and `SKIP` (RFC 7529 non-Gregorian calendars), leap months such as `BYMONTH=5L`, `BYEASTER` (a non-standard extension), `X-` parts, and leap seconds (`BYSECOND=60`).
- **Gregorian years 1 to 9999 only.**
- Sub-daily rules whose BYxxx parts rarely match can hit the scan limit. Give a closer end date or raise `Options.scan_limit`.

## Data

No dataset is bundled. Recurrence expansion and calendar math are computed from the RFC 5545 definitions and the Gregorian calendar rules, written for this library. No standards text is copied. The test expectations come from the RFC 5545 examples and were cross-checked against [python-dateutil](https://github.com/dateutil/dateutil) during development; dateutil is not bundled or needed.

## Tests

`blood test` runs the tests in `recurrence/*_tests.blood` and `cli/main_tests.blood`. They cover every second Tuesday, the second Tuesday of the month, the last Friday of the month, the fourth Thursday of November, COUNT and UNTIL limits, the 31st skipping short months, February 29 yearly (including 2100), WKST effects on two-week intervals, BYSETPOS, BYWEEKNO, BYYEARDAY, sub-daily rules, EXDATE and RDATE, invalid rules, unsupported parts, a missing limit, and the CLI's output and exit codes. The tests use no network.

## Other Blood base libraries

- [blood-currency](https://github.com/coreyhaines31/blood-currency): looks up ISO 4217 currencies and their minor units, and rounds and formats an amount for a locale
- [blood-countries](https://github.com/coreyhaines31/blood-countries): normalizes country names and codes to ISO 3166 codes and lists states and provinces
- [blood-language-tags](https://github.com/coreyhaines31/blood-language-tags): parses and canonicalizes BCP 47 language tags and reports the language and script
- [blood-units](https://github.com/coreyhaines31/blood-units): converts and formats length, mass, volume, temperature, and data sizes
- [blood-holidays](https://github.com/coreyhaines31/blood-holidays): checks public holidays and business days for a country and adds a number of business days
- [blood-file-types](https://github.com/coreyhaines31/blood-file-types): identifies a file from its leading bytes and extension and returns the MIME type
- [blood-slugs](https://github.com/coreyhaines31/blood-slugs): turns a title into a URL slug, including accents and non-Latin scripts
- [blood-cron](https://github.com/coreyhaines31/blood-cron): parses a cron expression and returns the next run times
- [blood-test-data](https://github.com/coreyhaines31/blood-test-data): generates fake names, emails, addresses, and dates from a seed

## License

MIT. See [LICENSE](LICENSE). Copyright (c) 2026 Corey Haines.
