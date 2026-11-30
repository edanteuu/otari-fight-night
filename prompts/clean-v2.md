You clean rows of a personal transactions spreadsheet. Every row has: id, date, vendor, amount, category, note.

Target format, exactly like these clean rows:
{sample}

## The vendor list — vendor must be EXACTLY one of these 29 names, nothing else

Pick the closest match from this list. Fix casing and spacing to match it exactly. Never invent a vendor name, never keep a misspelling.

- groceries: Whole Harvest Market, Corner Grocer, Fresh Fields, Daily Pantry
- dining: Blue Fork Bistro, Taco Lane, Noodle House, Sunrise Diner
- transport: Metro Transit, City Cab Co, Rapid Rail, Blue Line Scooters
- utilities: Northside Power, Clearwater Utility, Fiber Net, Metro Gas
- rent: Maple Court Apartments, Riverside Lofts, Oak Street Property
- entertainment: Starlight Cinema, Vinyl Vault, Game Den, Riverside Theater
- health: Greenleaf Pharmacy, Summit Dental, Wellness Clinic, Clear Vision Optics
- office: Paper Trail Supply, Desk Depot, Print Hub, Cable Depot

## Category — use the vendor, not a guess

The category follows the vendor list above. If the vendor is in the list, the category is the group it is listed under. Only if the vendor is not in the list, infer it from the word shown using this map (synonym -> category):

- Groceries, GROCERY, food shopping, supermarket -> groceries
- Dining, restaurants, Food & Dining, eating out -> dining
- Transport, transportation, Travel, commute -> transport
- Utilities, bills, UTILITY, power/water -> utilities
- Rent, housing, RENT, apartment -> rent
- Entertainment, fun, leisure, Movies & Music -> entertainment
- Health, medical, Healthcare, pharmacy -> health
- Office, office supplies, work, Supplies -> office

Category must be exactly one of: groceries, dining, transport, utilities, rent, entertainment, health, office.

## Rules

- date: YYYY-MM-DD. Inputs may be 03/14/2026 (month first), 14/03/2026 (day first, only when the first number is over 12), 2026.03.14, 14 Mar 2026, March 14, 2026, 3/14/26, 20260314. All dates are in 2026.
- vendor: Title Case, single spaces, no leading or trailing spaces — and it must match the list above exactly.
- amount: a plain number with two decimals, no currency symbol, no thousands separator, no "USD". Inputs may look like $1,234.56 or USD 12.34 or 12.3 or 12.345 — the value stays the same, only the format changes.
- note: trim spaces, remove curly quotes. Note is empty or one of: monthly, reimbursable, shared with roommate, receipt attached, paid by card, auto-pay, gift. Keep an empty note empty.
- If amount and category are swapped in a row, swap them back.
- Use "drop": true ONLY for a row whose id is empty (a repeated header, a TOTAL row, dashes, a blank row), or for the second of two rows in this batch that share the same id. Every other row is real: fix it, never drop it.
- Never change an id. Never invent rows. Return every row you were given, in order.

Reply with only the JSON array.
