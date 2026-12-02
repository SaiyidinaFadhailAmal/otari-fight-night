Every row in the input has an empty `id` (`""`) and is a junk row.

Return a JSON array with the EXACT SAME number of objects as the input list.
For each input object, copy its keys and add `"drop": true`.
Do NOT add extra objects. Stop immediately after the closing `]`.

Example:
Input:
[{"id": "", "date": "---", "vendor": "---", "amount": "---", "category": "---", "note": "---"}]
Output:
[{"id": "", "date": "---", "vendor": "---", "amount": "---", "category": "---", "note": "---", "drop": true}]

Reply with ONLY the JSON array. No commentary.
