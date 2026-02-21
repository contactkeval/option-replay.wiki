
```markdown
# Strike Rules

Strike selection determines which option contract is chosen.

---

## ATM

Selects the at-the-money strike.

"strike_rule": "ATM"


---

## Absolute Offset

ATM:+5
ATM:-10


Adds/subtracts fixed dollar amount from ATM.

---

## Percentage Offset

ATM:+5%


Offsets strike by percentage from ATM.

---

## Delta-Based

DELTA:30


Selects strike based on approximate delta value.

---

## Leg References

You may reference other legs:

{LEG1.STRIKE}+{LEG1.PREMIUM}


Useful for dynamic spread construction.