```markdown
# Configuration Reference

The engine is configured using a JSON file.

---

## Top-Level Fields

| Field | Type | Description |
|--------|------|------------|
| underlying | string | Stock ticker symbol |
| entry | object | Entry scheduling configuration |
| exit | object | Exit rules |
| strategy | object | Strategy definition |
| data_provider | object | Data provider settings |

---

## Complete Example

```json
{
  "underlying": "AAPL",
  "entry": {
    "start": "2026-01-01",
    "end": "2026-01-31",
    "mode": "daily_time",
    "date_match_type": "higher",
    "time_of_day": "9:45",
    "timezone": "America/New_York"
  },
  "exit": {
    "exit_by_days_to_expiry": 0,
    "max_days_in_trade": 1
  },
  "strategy": {
    "name": "double_diagonal",
    "legs": [
      { "side": "sell", "option_type": "call", "strike_rule": "ATM", "qty": 1, "expiration": 2 },
      { "side": "sell", "option_type": "put",  "strike_rule": "ATM", "qty": 1, "expiration": 2 },
      { "side": "buy",  "option_type": "call", "strike_rule": "ATM", "qty": 1, "expiration": 9 },
      { "side": "buy",  "option_type": "put",  "strike_rule": "ATM", "qty": 1, "expiration": 9 }
    ]
  },
  "data_provider": { "provider": "massive" }
}
