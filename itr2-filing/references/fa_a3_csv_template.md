# Schedule FA A3 — CSV Column Specification & Generation

## Column order (12 columns, 1-indexed)

| # | Header | Example value | Notes |
|---|---|---|---|
| 1 | Country/Region name | `United States of America` | Full country name |
| 2 | Country Name and Code | `002` | **Numeric code; "002" = USA. NOT the text name.** |
| 3 | Name of entity | `NVIDIA Corporation Common Stock(NVDA)` | No commas inside the name |
| 4 | Address of entity | `USA` | Keep simple; full address causes parse errors |
| 5 | ZIP Code | `99999` | Generic is fine |
| 6 | Nature of entity | `Company` or `Public` | See nature codes below |
| 7 | Date of acquiring the interest | `2024-06-13` | ISO 8601: YYYY-MM-DD only |
| 8 | Initial value of the investment | `970` | INR at acquisition; integer or decimal |
| 9 | Peak value of investment during the Period | `1652` | Peak INR value during calendar year |
| 10 | Closing balance | `1507` | INR value on Dec 31 |
| 11 | Total gross amount paid/credited with respect to holding | `0` | Dividends received; use `0` not `-` |
| 12 | Total gross proceeds from sale/redemption | `0` | Sale proceeds; use `0` not `-` |

## Nature of entity values accepted by portal

| Value | Use for |
|---|---|
| `Company` | Regular stocks (Apple, Microsoft, Amazon, etc.) |
| `Public` | Exchange-listed ETFs (ProShares, Direxion, sector ETFs) |
| `Trust` | REITs, business trusts |
| `Partnership` | LP/LLP structures |

**Do NOT use `ETF`** — the portal rejects it with "Nature of entity invalid".

## Country codes

| Country | Code |
|---|---|
| USA | `002` |
| UK | `007` |
| Singapore | `202` |
| Canada | `018` |

Find others in the portal's dropdown — use the numeric code, never the text label.

## Common entity name fixes

These names contain commas which break CSV parsing even with quoting:

| Original | Fixed |
|---|---|
| `Amazon.com, Inc.` | `Amazon.com Inc` |
| `Tesla, Inc.` | `Tesla Inc` |
| `Meta Platforms, Inc.` | `Meta Platforms Inc` |
| `Alphabet Inc., Class A` | `Alphabet Inc Class A` |

## Python script to generate A3 CSV from raw data

```python
import csv

HEADER = [
    "Country/Region name",
    "Country Name and Code",
    "Name of entity",
    "Address of entity",
    "ZIP Code",
    "Nature of entity",
    "Date of acquiring the interest",
    "Initial value of the investment",
    "Peak value of investment during the Period",
    "Closing balance",
    "Total gross amount paid/credited with respect to holding during the period",
    "Total gross proceeds from sale/redemption of investment/interest during the period",
]

def fix_entity_name(name):
    """Remove commas from entity names to prevent CSV parse errors."""
    return name.replace(",", "")

def format_date(date_str):
    """Ensure date is YYYY-MM-DD. Input can be DD/MM/YYYY or YYYY-MM-DD."""
    import re
    if re.match(r"\d{4}-\d{2}-\d{2}", date_str):
        return date_str
    # Try DD/MM/YYYY
    parts = date_str.split("/")
    if len(parts) == 3:
        return f"{parts[2]}-{parts[1]}-{parts[0]}"
    raise ValueError(f"Unknown date format: {date_str}")

def build_row(
    country_name: str,
    country_code: str,
    entity_name: str,
    address: str,
    zip_code: str,
    nature: str,
    acq_date: str,
    initial_val,
    peak_val,
    closing_val,
    dividends=0,
    proceeds=0,
):
    return [
        country_name,
        country_code,
        fix_entity_name(entity_name),
        address,
        zip_code,
        nature,
        format_date(acq_date),
        str(initial_val),
        str(peak_val) if str(peak_val) != "0" else "0",
        str(closing_val),
        str(dividends),
        str(proceeds),
    ]

def write_a3_csv(rows, output_path):
    with open(output_path, "w", newline="", encoding="utf-8") as f:
        writer = csv.writer(f, quoting=csv.QUOTE_ALL)
        writer.writerow(HEADER)
        for row in rows:
            writer.writerow(row)
    print(f"Written {len(rows)} rows to {output_path}")

# Example usage:
# rows = []
# rows.append(build_row(
#     "United States of America", "002",
#     "NVIDIA Corporation Common Stock(NVDA)",
#     "USA", "99999", "Company",
#     "2024-06-13", 970, 1652, 1507
# ))
# write_a3_csv(rows, "A3_final.csv")
```

## Upload procedure on portal

1. Schedule FA → A3 → "Upload CSV"
2. Download the portal's sample CSV first to confirm column order matches
3. Upload your CSV
4. If 0 entries added (silent failure): check column 2 (country code must be `"002"`)
5. If specific row errors: check date format and entity name commas
6. After upload, verify entry count matches expected (count rows in CSV − 1 for header)
7. **Remove trailing empty column:** if your CSV editor adds a 13th empty column, the portal will reject it. Open in a text editor and verify no trailing comma on header row.

## Schedule FA cutoff

Only include entries where the **acquisition date** is on or before **31 December** of the assessment year's prior calendar year (i.e., Dec 31 2025 for AY 2026-27).

Entries acquired on Jan 1 or later must be excluded — they fall in the next reporting period.

Peak value = 0 for a valid holding is suspicious — verify the entry is real before including.
