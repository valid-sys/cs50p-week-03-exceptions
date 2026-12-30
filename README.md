# CS50P Week 03: Exceptions

Lecture practice scripts and Problem Set 3 solutions covering runtime errors, `try`/`except`/`else` blocks, `ValueError`, `ZeroDivisionError`, and `KeyError` handling in Python.

## Repository Structure
- `problem_set03/` — CS50P Problem Set 3 solutions:
  - `fuel.py` — Calculates fuel tank percentage from fractions while handling invalid inputs and division by zero.
  - `taqueria.py` — Tracks a running total of menu orders until `Ctrl+D` (`EOFError`).
  - `grocery.py` — Builds a sorted, uppercase grocery list with item counts from user input.
  - `outdated.py` — Converts `MM/DD/YYYY` and `Month D, YYYY` dates into `YYYY-MM-DD` (ISO 8601) format.
  -   - `emoji.py` — Converts text emoji codes and aliases into Unicode emojis.

## How to Run
```bash
python3 problem_set03/fuel.py
```

## Example Output
```text
Fraction: 3/4
75%
```
