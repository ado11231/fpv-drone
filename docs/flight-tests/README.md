# Flight Tests

* Every flight test gets a short numbered report, like a real flight test program.
* Name: `FT-001-short-name.md`, `FT-002-...`. Numbers never get reused.
* Desk tests count too (props off), named `DT-001-...`.
* Keep them short. A failed test is still a report, and often the most useful one.

## Log

| # | Date | Firmware | What | Result |
| --- | --- | --- | --- | --- |
| | | | | |

## Template

Copy this into a new file.

```markdown
# FT-000: Title

| | |
| --- | --- |
| Date | YYYY-MM-DD |
| Firmware | Betaflight x.y.z / mine, commit abc1234 |
| Props | 45 mm 3-blade / 1811 |
| Battery | Pack # and voltage before |
| Place | Indoors / outdoors, conditions |

## Goal

One sentence. What am I trying to learn or prove?

## Setup

What changed since the last test. Settings, parts, code.

## Result

What happened. Numbers first: voltage after, flight time, top speed, loop time.
Link the log, chart or video.

## What Changes Next

What I do differently because of this test.
```
