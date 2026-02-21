```markdown
# Entry Modes

## daily_time

Enters one trade per trading day within the specified date range.

---

## Required Fields

| Field | Description |
|--------|------------|
| start | Start date (YYYY-MM-DD) |
| end | End date |
| time_of_day | Entry time (HH:MM) |
| timezone | IANA timezone |
| date_match_type | Expiration selection logic |

---

## date_match_type Values

| Value | Meaning |
|--------|---------|
| higher | Next expiration after target DTE |
| lower | Previous expiration before target |
| nearest | Closest expiration |
| exact | Requires exact DTE match |
