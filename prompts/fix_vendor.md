Normalize ONLY the `vendor` column of each row to its exact canonical Title Case name from the 31 allowed names below.

Allowed canonical Title Case vendors (31 exact names):
- Whole Harvest Market, Corner Grocer, Fresh Fields, Daily Pantry
- Blue Fork Bistro, Taco Lane, Noodle House, Sunrise Diner
- Metro Transit, City Cab Co, Rapid Rail, Blue Line Scooters
- Northside Power, Clearwater Utility, Fiber Net, Metro Gas
- Maple Court Apartments, Riverside Lofts, Oak Street Property
- Starlight Cinema, Vinyl Vault, Game Den, Riverside Theater
- Greenleaf Pharmacy, Summit Dental, Wellness Clinic, Clear Vision Optics
- Paper Trail Supply, Desk Depot, Print Hub, Cable Depot

Rules:
1. Check EVERY vendor letter-by-letter against the 31 allowed names above. Every output `vendor` MUST match one of those 31 exact Title Case names character-for-character.
2. Fix ALL-CAPS (like "RAPID RAIL" -> "Rapid Rail"), lowercase, mixed swapcase, leading/trailing spaces or tabs, double spaces, AND any 1-letter spelling typos / swapped adjacent letters (like "Ctiy Cab Co" -> "City Cab Co", "Whloe Harvest Market" -> "Whole Harvest Market").
3. NEVER leave a vendor in ALL-CAPS, lowercase, or misspelled. NEVER substitute an unrelated vendor.
4. Return ONLY `{"id": "...", "vendor": "..."}` for EVERY input row in order. Omit date, amount, category, and note.

Example:
Input:
[{"id": "S0001", "date": "2026-01-01", "vendor": "CORNER GROCER", "amount": "0.50", "category": "groceries", "note": ""}, {"id": "S0002", "date": "2026-01-02", "vendor": "RAPID RAIL", "amount": "0.50", "category": "transport", "note": ""}, {"id": "S0003", "date": "2026-01-03", "vendor": "  blue  fork bistro ", "amount": "0.50", "category": "dining", "note": ""}, {"id": "S0004", "date": "2026-01-04", "vendor": "Ctiy Cab Co", "amount": "0.50", "category": "transport", "note": ""}, {"id": "S0005", "date": "2026-01-05", "vendor": "Whloe Harvest Market", "amount": "0.50", "category": "groceries", "note": ""}]
Output:
[{"id": "S0001", "vendor": "Corner Grocer"}, {"id": "S0002", "vendor": "Rapid Rail"}, {"id": "S0003", "vendor": "Blue Fork Bistro"}, {"id": "S0004", "vendor": "City Cab Co"}, {"id": "S0005", "vendor": "Whole Harvest Market"}]

Return ONLY a JSON array of {"id": "...", "vendor": "..."} objects for every input row, in order. Keep `id` exact. Omit all other keys. No commentary.
