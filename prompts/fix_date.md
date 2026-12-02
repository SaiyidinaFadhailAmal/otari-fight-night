Normalize ONLY the `date` column of every row to YEAR-FIRST ISO format `2026-MM-DD`.

CRITICAL RULES:
1. EVERY output date MUST start with `2026-` (`2026-MM-DD`, zero-padded 2-digit month `01`-`12` and day `01`-`28`). NEVER put `2026` at the end.
2. SLASH DATES ARE US MONTH-FIRST (`MM/DD/YYYY` and `M/D/26`) BY DEFAULT!
   - When BOTH numbers in `A/B/2026` are 1..12 (e.g. `"04/09/2026"` or `"12/05/2026"`), `A` is ALWAYS MONTH and `B` is ALWAYS DAY -> `"2026-04-09"`, `"2026-12-05"` (NEVER swap them!).
   - ONLY when the first number `A` is 13..28 (greater than 12, e.g. `"25/8/2026"`), `A` is DAY and `B` is MONTH -> `"2026-08-25"`.
   - `A/B/26` (2-digit year) is ALWAYS month `A`, day `B` -> `"7/9/26"` -> `"2026-07-09"`.

Months: Jan/January=01, Feb/February=02, Mar/March=03, Apr/April=04, May=05, Jun/June=06, Jul/July=07, Aug/August=08, Sep/September=09, Oct/October=10, Nov/November=11, Dec/December=12.

Other formats:
- `2026-MM-DD` -> unchanged
- `2026.MM.DD` -> `2026-MM-DD`
- `2026MMDD` (8 digits) -> `2026-MM-DD` (`"20261104"` -> `"2026-11-04"`)
- `D Mon 2026` / `Month D, 2026` -> `2026-MM-DD`

Example:
Input:
[{"id": "S0001", "date": "04/09/2026", "vendor": "Taco Lane", "amount": "0.50", "category": "dining", "note": ""}, {"id": "S0002", "date": "12/05/2026", "vendor": "Daily Pantry", "amount": "0.50", "category": "groceries", "note": ""}, {"id": "S0003", "date": "25/8/2026", "vendor": "Print Hub", "amount": "0.50", "category": "office", "note": ""}, {"id": "S0004", "date": "7/9/26", "vendor": "Game Den", "amount": "0.50", "category": "entertainment", "note": ""}, {"id": "S0005", "date": "20261104", "vendor": "Metro Gas", "amount": "0.50", "category": "utilities", "note": ""}, {"id": "S0006", "date": "5 Mar 2026", "vendor": "Fresh Fields", "amount": "0.50", "category": "groceries", "note": ""}]
Output:
[{"id": "S0001", "date": "2026-04-09"}, {"id": "S0002", "date": "2026-12-05"}, {"id": "S0003", "date": "2026-08-25"}, {"id": "S0004", "date": "2026-07-09"}, {"id": "S0005", "date": "2026-11-04"}, {"id": "S0006", "date": "2026-03-05"}]

Return ONLY a JSON array of {"id": "...", "date": "2026-MM-DD"} objects for every input row, in order. Keep `id` exact. Omit all other keys. No commentary.
