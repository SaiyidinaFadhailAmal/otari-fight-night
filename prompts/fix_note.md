Normalize ONLY the `note` column of every row.

Rules:
1. Remove curly quotes (“ and ”) and straight quotes around the text.
2. Remove leading and trailing spaces and tabs (\t).
3. Collapse multiple internal spaces into a single space.
4. If `note` is empty ("") or only spaces/tabs, return "". NEVER invent or guess a note.

Valid clean non-empty notes:
monthly, reimbursable, shared with roommate, receipt attached, paid by card, auto-pay, gift.

Example:
Input:
[{"id": "S0001", "date": "2026-01-01", "vendor": "Daily Pantry", "amount": "0.50", "category": "groceries", "note": ""}, {"id": "S0002", "date": "2026-01-02", "vendor": "Taco Lane", "amount": "0.50", "category": "dining", "note": "   "}, {"id": "S0003", "date": "2026-01-03", "vendor": "Print Hub", "amount": "0.50", "category": "office", "note": "“monthly”"}, {"id": "S0004", "date": "2026-01-04", "vendor": "Metro Gas", "amount": "0.50", "category": "utilities", "note": "  shared  with  roommate   "}, {"id": "S0005", "date": "2026-01-05", "vendor": "Game Den", "amount": "0.50", "category": "entertainment", "note": "\tauto-pay"}]
Output:
[{"id": "S0001", "note": ""}, {"id": "S0002", "note": ""}, {"id": "S0003", "note": "monthly"}, {"id": "S0004", "note": "shared with roommate"}, {"id": "S0005", "note": "auto-pay"}]

Return ONLY a JSON array of {"id": "...", "note": "..."} objects for every input row, in order. Keep `id` exact. Omit all other keys. No commentary.
