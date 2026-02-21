# Strategy Structure

A strategy consists of one or more option legs.

---

## Strategy Object

| Field | Description |
|--------|------------|
| name | Strategy name |
| legs | Array of legs |

---

## Leg Definition

| Field | Type | Description |
|--------|------|------------|
| side | buy / sell |
| option_type | call / put |
| strike_rule | Strike selection rule |
| qty | Number of contracts |
| expiration | Days to expiry |

---

## Example

```json
{
  "name": "vertical_spread",
  "legs": [
    { "side": "sell", "option_type": "call", "strike_rule": "ATM", "qty": 1, "expiration": 30 },
    { "side": "buy",  "option_type": "call", "strike_rule": "ATM:+10", "qty": 1, "expiration": 30 }
  ]
}
