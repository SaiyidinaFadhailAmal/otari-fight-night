Normalize ONLY the `amount` column of every row to a plain decimal string with EXACTLY two decimal places (no `$`, no `USD`, no commas, no spaces).

Rules:
1. Swapped columns check FIRST: if `amount` is empty ("") OR contains letters/category text (not a number) AND `category` contains a number/price, take the numeric value from `category` and format it.
2. Remove currency symbols (`$`, `USD`), thousands commas (`,`), spaces, and tabs.
3. Ensure EXACTLY two decimal places:
   - One decimal digit (e.g. "3001.2") -> append a trailing zero ("3001.20").
   - Three decimal digits (e.g. "5120.500") -> drop the trailing zero ("5120.50").
   - Never round or change any digits.

Examples:
- amount: "$4,567.80" -> "4567.80"
- amount: "3001.2" -> "3001.20"
- amount: "5120.500" -> "5120.50"
- amount: "USD 0.50" -> "0.50"
- amount: "0.50 USD" -> "0.50"
- amount: "$ 0.95" -> "0.95"
- amount: "Food & Dining", category: "$ 9,010.00" -> "9010.00"
- amount: "", category: "4,200.05" -> "4200.05"

Return ONLY a JSON array of {"id": "...", "amount": "..."} objects for every input row, in order. Keep `id` exact. Omit all other keys. No commentary.
