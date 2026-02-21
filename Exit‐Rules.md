# Exit Rules

Exit rules determine when a trade is closed.

Multiple rules can be active.
The earliest triggered condition exits the trade.

---

## exit_by_days_to_expiry

Closes N days before expiration.

"exit_by_days_to_expiry": 0


0 = exit at expiration day.

---

## max_days_in_trade

Maximum holding period from entry date.

"max_days_in_trade": 1


Closes after one trading day.