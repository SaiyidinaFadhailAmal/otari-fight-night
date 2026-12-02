Normalize ONLY the `date` column of every row to YEAR-FIRST ISO format `2026-MM-DD`.

CRITICAL:
- EVERY output date MUST start with `2026-` (`2026-MM-DD`, zero-padded 2-digit month `01`-`12` and day `01`-`28`).
- NEVER put `2026` at the end!

Months: Jan/January=01, Feb/February=02, Mar/March=03, Apr/April=04, May=05, Jun/June=06, Jul/July=07, Aug/August=08, Sep/September=09, Oct/October=10, Nov/November=11, Dec/December=12.

Formats:
- `2026-MM-DD` -> unchanged
- `2026.MM.DD` -> `2026-MM-DD`
- `2026MMDD` (8 digits) -> `2026-MM-DD` (`"20261104"` -> `"2026-11-04"`)
- `D Mon 2026` / `Month D, 2026` -> `2026-MM-DD`
- `A/B/26` -> ALWAYS month A, day B (`"7/9/26"` -> `"2026-07-09"`)
- `A/B/2026`: if `A > 12`, A is DAY and B is MONTH (`"25/8/2026"` -> `"2026-08-25"`); if `A <= 12`, A is MONTH and B is DAY (`"04/09/2026"` -> `"2026-04-09"`).

Example:
Input:
[{"id": "S0001", "date": "04/09/2026", "vendor": "Taco Lane", "amount": "0.50", "category": "dining", "note": ""}, {"id": "S0002", "date": "25/8/2026", "vendor": "Print Hub", "amount": "0.50", "category": "office", "note": ""}, {"id": "S0003", "date": "7/9/26", "vendor": "Game Den", "amount": "0.50", "category": "entertainment", "note": ""}, {"id": "S0004", "date": "20261104", "vendor": "Metro Gas", "amount": "0.50", "category": "utilities", "note": ""}, {"id": "S0005", "date": "5 Mar 2026", "vendor": "Daily Pantry", "amount": "0.50", "category": "groceries", "note": ""}]
Output:
[{"id": "S0001", "date": "2026-04-09"}, {"id": "S0002", "date": "2026-08-25"}, {"id": "S0003", "date": "2026-07-09"}, {"id": "S0004", "date": "2026-11-04"}, {"id": "S0005", "date": "2026-03-05"}]

Return ONLY a JSON array of {"id": "...", "date": "2026-MM-DD"} objects for every input row, in order. Keep `id` exact. Omit all other keys. No commentary.
