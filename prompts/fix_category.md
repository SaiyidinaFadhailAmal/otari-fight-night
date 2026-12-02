Set ONLY the `category` column of every row to one of the 8 exact lowercase categories:
groceries, dining, transport, utilities, rent, entertainment, health, office.

Exact vendor groups (each vendor ALWAYS maps to its group's category):
- groceries: Whole Harvest Market, Corner Grocer, Fresh Fields, Daily Pantry
- dining: Taco Lane, Noodle House, Sunrise Diner, Blue Fork Bistro
- transport: Metro Transit, City Cab Co, Rapid Rail, Blue Line Scooters
- utilities: Metro Gas, Fiber Net, Northside Power, Clearwater Utility
- rent: Maple Court Apartments, Riverside Lofts, Oak Street Property
- entertainment: Starlight Cinema, Vinyl Vault, Game Den, Riverside Theater
- health: Greenleaf Pharmacy, Summit Dental, Wellness Clinic, Clear Vision Optics
- office: Cable Depot, Desk Depot, Paper Trail Supply, Print Hub

CRITICAL RULES:
1. EVERY row MUST output one of the 8 exact lowercase words above. NEVER output `""` (empty), a number, uppercase, spaces/tabs (`\t`), or a synonym!
2. Always match the row's `vendor` to its exact group above (note: Blue Fork Bistro is ALWAYS `dining`, Cable Depot is ALWAYS `office`, Metro Gas is ALWAYS `utilities`).
3. Synonym guide: housing/apartment -> rent; leisure/fun/Movies & Music -> entertainment; bills/power/water -> utilities; medical/Healthcare/pharmacy -> health; supermarket/food shopping/GROCERY -> groceries; restaurants/Food & Dining/eating out -> dining; transportation/Travel/commute -> transport; office supplies/work/Supplies -> office.
4. Return ONLY `{"id": "...", "category": "..."}` for EVERY input row in exact order. Keep `id` exact. Omit all other keys.

Example:
Input:
[{"id": "S0001", "date": "2026-01-01", "vendor": "Oak Street Property", "amount": "0.50", "category": "housing", "note": ""}, {"id": "S0002", "date": "2026-01-02", "vendor": "Metro Gas", "amount": "0.50", "category": "", "note": ""}, {"id": "S0003", "date": "2026-01-03", "vendor": "Cable Depot", "amount": "0.50", "category": "Supplies", "note": ""}, {"id": "S0004", "date": "2026-01-04", "vendor": "Blue Fork Bistro", "amount": "0.50", "category": "\tdining", "note": ""}, {"id": "S0005", "date": "2026-01-05", "vendor": "Rapid Rail", "amount": "0.50", "category": "commute", "note": ""}]
Output:
[{"id": "S0001", "category": "rent"}, {"id": "S0002", "category": "utilities"}, {"id": "S0003", "category": "office"}, {"id": "S0004", "category": "dining"}, {"id": "S0005", "category": "transport"}]

Return ONLY a JSON array of {"id": "...", "category": "..."} objects for every input row, in exact order. Keep `id` exact. Omit all other keys. No commentary.
