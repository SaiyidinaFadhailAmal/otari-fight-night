Set ONLY the `category` column of every row to one of the 8 exact lowercase categories:
groceries, dining, transport, utilities, rent, entertainment, health, office.

Exact vendor groups (each vendor ALWAYS maps to its group's category):
- groceries: Whole Harvest Market, Corner Grocer, Fresh Fields, Daily Pantry
- dining: Blue Fork Bistro, Taco Lane, Noodle House, Sunrise Diner
- transport: Metro Transit, City Cab Co, Rapid Rail, Blue Line Scooters
- utilities: Metro Gas, Fiber Net, Northside Power, Clearwater Utility
- rent: Maple Court Apartments, Riverside Lofts, Oak Street Property
- entertainment: Starlight Cinema, Vinyl Vault, Game Den, Riverside Theater
- health: Greenleaf Pharmacy, Summit Dental, Wellness Clinic, Clear Vision Optics
- office: Cable Depot, Desk Depot, Paper Trail Supply, Print Hub

Rules:
1. Match the row's `vendor` to its exact group above and output that lowercase category name.
2. Never output synonyms (housing/apartment -> rent, leisure/fun -> entertainment, bills/power/water -> utilities, medical/pharmacy -> health, supermarket/food shopping -> groceries, restaurants/eating out -> dining, Travel/commute -> transport, Supplies/work -> office), uppercase, blanks, or swapped numbers.
3. Return ONLY `{"id": "...", "category": "..."}` for EVERY input row in exact order. Keep `id` exact. Omit all other keys.

Example:
Input:
[{"id": "S0001", "date": "2026-01-01", "vendor": "Oak Street Property", "amount": "0.50", "category": "housing", "note": ""}, {"id": "S0002", "date": "2026-01-02", "vendor": "Metro Gas", "amount": "0.50", "category": "utilities", "note": ""}, {"id": "S0003", "date": "2026-01-03", "vendor": "Cable Depot", "amount": "0.50", "category": "Supplies", "note": ""}, {"id": "S0004", "date": "2026-01-04", "vendor": "Rapid Rail", "amount": "0.50", "category": "", "note": ""}]
Output:
[{"id": "S0001", "category": "rent"}, {"id": "S0002", "category": "utilities"}, {"id": "S0003", "category": "office"}, {"id": "S0004", "category": "transport"}]

Return ONLY a JSON array of {"id": "...", "category": "..."} objects for every input row, in exact order. Keep `id` exact. Omit all other keys. No commentary.
