Detect duplicate `id` values inside this input list.

Rules:
1. Scan EVERY `id` in the input list and count how many times each exact `id` appears.
2. Output a compact JSON array with the EXACT SAME number of items and order as the input. Stop immediately after the closing `]`.
3. Each output object MUST contain ONLY `"id"` (and `"drop": true` ONLY if that exact `id` appears 2 or more times anywhere in this input list).
4. NEVER copy date, vendor, amount, category, or note into the output. All columns are already clean — ONLY report `"id"` (and `"drop": true` for duplicates).
5. If an `id` appears 2 or more times (even if separated by other rows): mark EVERY occurrence of that `id` (BOTH the first and later occurrences!) with `"drop": true`.
6. If an `id` appears ONLY ONCE in the entire list: output `{"id": "<id>"}` WITHOUT `"drop"`.

Example 1 (6 rows where S0002 appears twice and S0005 appears twice):
Input:
[{"id": "S0001", "date": "2026-01-01", "vendor": "Print Hub", "amount": "0.50", "category": "office", "note": ""}, {"id": "S0002", "date": "2026-01-02", "vendor": "Cable Depot", "amount": "0.50", "category": "office", "note": ""}, {"id": "S0005", "date": "2026-01-03", "vendor": "Desk Depot", "amount": "0.50", "category": "office", "note": ""}, {"id": "S0003", "date": "2026-01-04", "vendor": "Print Hub", "amount": "0.50", "category": "office", "note": ""}, {"id": "S0002", "date": "2026-01-02", "vendor": "Cable Depot", "amount": "0.50", "category": "office", "note": ""}, {"id": "S0005", "date": "2026-01-03", "vendor": "Desk Depot", "amount": "0.50", "category": "office", "note": ""}]
Output:
[{"id": "S0001"}, {"id": "S0002", "drop": true}, {"id": "S0005", "drop": true}, {"id": "S0003"}, {"id": "S0002", "drop": true}, {"id": "S0005", "drop": true}]

Example 2 (all ids are unique -> NO "drop" key anywhere):
Input:
[{"id": "S0001", "date": "2026-01-01", "vendor": "Taco Lane", "amount": "0.50", "category": "dining", "note": ""}, {"id": "S0002", "date": "2026-01-02", "vendor": "Noodle House", "amount": "0.50", "category": "dining", "note": ""}, {"id": "S0003", "date": "2026-01-03", "vendor": "Sunrise Diner", "amount": "0.50", "category": "dining", "note": ""}]
Output:
[{"id": "S0001"}, {"id": "S0002"}, {"id": "S0003"}]

Return ONLY the compact JSON array of {"id": "..."} objects and stop immediately after `]`. Omit all other keys. No commentary.
