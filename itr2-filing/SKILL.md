---
name: itr2-filing
description: >
  Expert guide for filing ITR-2 on India's incometax.gov.in portal for AY 2026-27 (FY 2025-26).
  Use this skill whenever the user mentions: ITR-2, Indian income tax return, Schedule FA,
  Schedule CG, STCG/LTCG, 26AS verification, AIS, Form 16, TDS reconciliation, Schedule FSI,
  DTAA FTC, 234B/234C interest, SAT payment, or wants to file their Indian taxes directly on
  the IT portal without ClearTax or other paid tools. Also trigger for questions about equity
  ETF classification (111A vs slab), Schedule FA A3 CSV upload errors, or Table F quarterly
  STCG breakup. Covers the full end-to-end workflow: data gathering → schedule entry → validation
  error fixes → SAT computation → submission.
---

# ITR-2 Filing — AY 2026-27 (FY 2025-26)

This skill captures a complete, battle-tested workflow for filing ITR-2 directly on
incometax.gov.in, with deep notes on every tricky edge case encountered in practice.

## Who needs ITR-2?

ITR-2 is for individuals/HUFs with:
- Salary income (any amount)
- Capital gains (equity, MF, ETF, foreign stocks)
- Foreign assets / Schedule FA (RSU, US brokerage accounts)
- Foreign source income / DTAA claims
- Income from other sources (dividends, interest, crypto)
- No business income (use ITR-3 if you have that)

## Quick-start: Files to collect first

Before touching the portal, gather these:

| Document | Source | Used For |
|---|---|---|
| Form 16 Part A + B | Employer | Salary, TDS, perquisites |
| 26AS | IT portal → AIS/TIS | Cross-check all TDS, TCS |
| AIS (Annual Information Statement) | IT portal | Dividends, interest, SFT data |
| Zerodha Tax P&L / broker tax report | Broker portal | STCG, LTCG, quarterly breakup |
| INDmoney / Kuvera consolidated report | App export | MF LTCG, foreign holdings |
| ClearTax FA export or INDmoney FA xlsx | App export | Schedule FA A3 pre-filled data |
| Morgan Stanley / Shareworks 1042-S | RSU broker | US tax withheld for FTC |
| Form 67 (if FTC claimed) | File separately first | DTAA relief Sec 90 |

---

## Regime choice

**New Tax Regime (default from AY 2024-25):**
- No deductions except 80CCD(2) (employer NPS)
- Standard deduction ₹75,000 on salary
- AMT / AMTC: not applicable → remove these schedules
- ESOP deferment: only for DPIIT-recognised startups; Amazon/MNC = not eligible

**Old Tax Regime:** allows 80C, 80D, HRA, etc. — choose only if deductions exceed the regime difference.

---

## Schedule S — Salary

### Nature of Employment codes
- Central Govt → `CG`
- State Govt → `SG`
- PSU → `PSU`
- Pensioners → `PEN`
- **Private company (Amazon, TCS, Infosys, etc.) → `OTH`** ← most common mistake; portal may leave blank

### Perquisites 17(2) — RSU / ESOP
- Nature: **"Other benefits or amenities"**
- Description: keep it simple, e.g. `RSU Amazon` — portal accepts free text
- Amount: FMV at vest × shares vested (from Form 16 / Annexure II)

### Profit in lieu of salary 17(3)
If you have no profit in lieu entry, delete any auto-populated blank row.
A row with NatureDesc = "NA" and amount ₹0 causes a portal validation error: *"Please select dropdown"*.
Fix: delete the row entirely in the UI.

---

## Schedule CG — Capital Gains

### ETF / equity classification (critical)

| Security | Classification | Tax Rate | Why |
|---|---|---|---|
| Equity shares (NSE/BSE listed, STT paid) | STCG 111A / LTCG 112A | 20% / 12.5% | STT on exchange |
| Equity ETF (Nifty, Bank Nifty, Metal ETF, etc.) | **111A / 112A** | 20% / 12.5% | Treated as equity, STT paid |
| Gold ETF (GOLDBEES, SILVERBEES) | **Slab rate / 12.5% LTCG** | Slab / 12.5% | Non-equity |
| Liquid ETF (LIQUIDCASE, etc.) | **Slab rate** | Slab | Non-equity |
| MF — equity oriented (>65% equity) | 111A / 112A | 20% / 12.5% | |
| MF — debt / hybrid <65% | Slab / 12.5% LTCG | | |

**METALIETF (Mirae Asset Nifty Metal ETF) = equity ETF → 111A.** Tracks Nifty Metal Index; units listed on NSE; STT paid → same treatment as equity.

### STCG holding period changes (Budget 2024)
- Listed equity / equity ETF / equity MF: **< 12 months** = short term
- Debt MF (post Apr 2023): always slab regardless of holding

### Schedule CG entry format
For STCG 111A (A(I)(1)):
- Full value of consideration (total sale proceeds)
- Cost of acquisition (purchase cost)
- Expenditure on transfer (brokerage, STT if not included)
- Net STCG = proceeds − cost − expenses

For LTCG 112A: same structure; grandfather clause applies for pre-Jan 31 2018 acquisition.

### LTCG loss
LTCG loss can only be set off against LTCG profit. If no LTCG profit → carry forward via Schedule CFL for 8 years.

---

## Schedule CG — Table F (Quarterly STCG for 234C)

The portal requires quarterly breakup of STCG for computing 234C interest.
Sum across all quarters must exactly equal the BFLA figure (after set-off), not the gross STCG.

### How to compute quarterly breakup
1. Get tradewise P&L from broker (Zerodha: Reports → Tax P&L → Tradewise)
2. Assign each exit trade to a quarter by exit date:
   - Q1: up to 15 Jun
   - Q2: up to 15 Sep
   - Q3: up to 15 Dec
   - Q4: up to 15 Mar
   - Q5: 16–31 Mar
3. Sum STCG by quarter per asset class (111A separately from slab rate)
4. **Negative quarters → enter ₹0** (not negative values)
5. **Scale positive quarters** so they sum to the BFLA target:
   - Scale factor = BFLA target ÷ (sum of positive quarters only)
   - Apply to each positive quarter; round to nearest ₹1; adjust last quarter for any rounding residual

**Example (AY 2026-27, STCG 111A BFLA = ₹1,74,633):**
- Q1 = −₹7,528 → **₹0**
- Q2 = +₹31,884 → scaled: ₹25,646
- Q3 = +₹1,85,225 → scaled: ₹1,48,987
- Q4 = −₹2,264 → **₹0**
- Q5 = −₹32,285 → **₹0**
- Total = ₹25,646 + ₹1,48,987 = **₹1,74,633** ✓

---

## Schedule OS — Other Sources

### Dividends
- Indian equity dividends: from broker P&L or AIS (prefer AIS if different — AIS is what IT dept has)
- MF dividends: from consolidated statement or AIS
- Foreign dividends (US stocks via Alpaca/INDmoney): from broker statement; also enters Schedule FSI

### Interest
- FD interest: from bank TDS certificate / Form 16A / AIS
- Savings account interest: self-compute from bank statement (deduct ₹10,000 under 80TTA in old regime; not available in new regime — enter gross)

### AIS vs broker discrepancy
AIS reflects amounts credited in FY. Some dividends declared in Mar have ex-date in Mar but credit in Apr → appear in next FY's AIS. Use broker/company data if clearly FY 2025-26 transactions.

---

## Schedule FSI — Foreign Source Income

### US dividends (Alpaca / Morgan Stanley RSU)
- Country: USA
- Income head: Other Sources
- Amount: gross dividend in INR (convert at SBI TT buying rate on credit date)
- Tax paid abroad: US withheld tax (usually 25% for NR, or 15% under DTAA Art 10)
- Section: 90 (India–US DTAA)
- DTAA Article: 10

### FTC computation
- FTC = min(Indian tax on foreign income, foreign tax withheld)
- Appears in Schedule TR (auto-populated from FSI)
- File **Form 67** separately on the portal *before* filing ITR-2

---

## Schedule FA — Foreign Assets

### A2: Custodial Accounts (brokerage accounts)
One row per account:
- Country: USA / 002
- Name of institution: e.g. Alpaca Securities LLC
- Account number
- Account opening date
- Peak balance during the year (in INR, use SBI TT rates)
- Closing balance

### A3: Foreign Equity / Debt Interest — CSV Upload

The portal allows bulk CSV upload. This is the only practical way for 100+ stock holdings.

**CSV format (12 columns, all quoted with QUOTE_ALL):**

```
"Country/Region name","Country Name and Code","Name of entity","Address of entity","ZIP Code","Nature of entity","Date of acquiring the interest","Initial value of the investment","Peak value of investment during the Period","Closing balance","Total gross amount paid/credited...","Total gross proceeds..."
```

**Critical format rules (each one will silently fail or error if wrong):**

| Field | Correct | Wrong | Notes |
|---|---|---|---|
| Country Name and Code | `"002"` | `"UNITED_STATES_OF_AMERICA"` | Must be numeric code |
| Date format | `"2024-06-13"` (YYYY-MM-DD) | `"13/06/2024"` | ISO date only |
| Address | `"USA"` | `"1 Main St, New York, NY"` | Simple; no commas |
| ZIP Code | `"99999"` | actual ZIP | Avoid commas/spaces |
| Nature | `"Company"` or `"Public"` | `"ETF"` | ETF is invalid; use Public for exchange-listed |
| Commas in entity name | `"Amazon.com Inc"` | `"Amazon.com, Inc."` | Commas break CSV parsing |
| Column count | 12 | 13 | No trailing empty column |
| Dashes for zero | `"0"` | `"-"` | Portal rejects dashes |

**Country/Region name:** `"United States of America"`
**Country Name and Code:** `"002"` (always this for USA)

**Pro ETF → Public fix:** ProShares ETFs, commodity ETFs — Nature field must be `"Public"` (exchange-listed entity), not `"ETF"`.

**Schedule FA cutoff date:** Only holdings as of **31 December 2025** (calendar year-end, not FY-end). Exclude entries acquired or whose reference date is after Dec 31.

### Generating A3 CSV from INDmoney / ClearTax export
1. Export FA data from app (INDmoney gives per-lot detail; ClearTax gives aggregated)
2. For per-lot data (e.g., Alpaca via INDmoney): each lot = one row; same stock can have many rows — these are NOT duplicates, they are separate purchase lots
3. Augment with Morgan Stanley RSU lots (from Shareworks statement)
4. Remove any entries with acquisition date after Dec 31
5. Fix format issues per table above
6. Save as CSV with `csv.QUOTE_ALL`; verify no trailing 13th empty column

**Python snippet for QUOTE_ALL CSV:**
```python
import csv

with open('A3_final.csv', 'w', newline='', encoding='utf-8') as f:
    writer = csv.writer(f, quoting=csv.QUOTE_ALL)
    writer.writerow([header columns...])
    for row in data:
        writer.writerow(row)
```

---

## TDS Verification against 26AS

Cross-check every TDS entry:

| Section | Deductor | What to verify |
|---|---|---|
| 192 | Employer | Matches Form 16 Part A; largest TDS entry |
| 194A | Bank | FD interest TDS; multiple entries if multiple FDs |
| 194K | MF house | Dividend TDS from MF payouts |
| 206CQ | Bank (LRS) | TCS on foreign remittance; ₹0 if total LRS < ₹7L/year |

**LRS TCS threshold:** ₹7 lakh per financial year (across all banks). If total LRS < ₹7L → no TCS → TDS 3/TCS section stays blank.

---

## 234B and 234C Interest

### 234B — Advance tax shortfall
Charged when advance tax paid < 90% of assessed tax liability.
- If no advance tax paid at all: 234B = 1% per month × (net tax liability − TDS) × months from April to assessment month
- Assessment month: June for returns filed by July 31

### 234C — Deferment of advance tax instalments
Charged on each instalment shortfall:
- 15 Jun: 15% of tax due
- 15 Sep: 45% cumulative
- 15 Dec: 75% cumulative
- 15 Mar: 100% cumulative

For STCG/LTCG, quarterly values from Table F feed the 234C calculation.
Portal auto-computes 234B and 234C once all schedules are filled — you don't need to compute manually, but verify they match your estimate.

**Quick estimate:**
Net advance tax required = Gross tax − TDS
If no advance tax paid: 234B ≈ 1% × net_required × months; 234C from quarterly shortfalls

---

## SAT — Self Assessment Tax

SAT = Total tax payable − TDS already deducted − Advance tax paid

Pay via incometax.gov.in → e-Pay Tax → Income Tax → Self Assessment Tax (300)

After payment, note:
- **BSR code** of the bank branch
- **Challan serial number**
- **Date of deposit**
- **Amount**

Enter these in Schedule IT (Tax Payments) in the ITR.

---

## Common Portal Validation Errors

| Error | Cause | Fix |
|---|---|---|
| "Please select dropdown" in Schedule S | Blank row in Profit in lieu of salary 17(3) | Delete the blank row |
| "Category A: Table F quarterly STCG does not match BFLA" | Table F not filled | Enter quarterly STCG per asset class |
| "Nature of entity invalid" in FA A3 | Nature = "ETF" | Change to "Public" |
| CSV upload — 0 entries added silently | Country code is text, not "002" | Use numeric "002" |
| CSV errors for specific rows (Country/Date) | Commas in entity name, wrong date format | Fix entity names, use YYYY-MM-DD |
| "NatureOfEmployment blank" or wrong regime | JSON field blank or wrong value | Set "OTH" for private employers |

---

## Part B-TI and Part B-TTI verification

Before submitting, verify:
- **Gross Total Income** = Salary + STCG + LTCG + OS (dividends + interest)
- **Deductions** = 0 (new regime) or sum of applicable deductions (old regime)
- **Total Income** = Gross Total Income − Deductions (rounded to nearest ₹10)
- **Tax on Total Income** = per new regime slab rates
- **Surcharge** = 10% if total income > ₹50L; 15% if > ₹1Cr
- **Cess** = 4% on (tax + surcharge)
- **Relief u/s 87A** = ₹0 if total income > ₹5L (new regime) or ₹12.75L (new regime FY26)
- **DTAA relief** = FTC amount from Schedule TR
- **Net tax** = tax + surcharge + cess − 87A − FTC
- **234B + 234C** = computed by portal
- **Aggregate liability** = net tax + 234B + 234C
- **TDS credit** = sum from Schedule TDS 1/2/3
- **Balance payable / refund** = aggregate liability − TDS − advance tax − SAT

---

## New Tax Regime Slabs (AY 2026-27)

| Income | Rate |
|---|---|
| Up to ₹4,00,000 | Nil |
| ₹4,00,001 – ₹8,00,000 | 5% |
| ₹8,00,001 – ₹12,00,000 | 10% |
| ₹12,00,001 – ₹16,00,000 | 15% |
| ₹16,00,001 – ₹20,00,000 | 20% |
| ₹20,00,001 – ₹24,00,000 | 25% |
| Above ₹24,00,000 | 30% |

Note: Special rate income (STCG 111A @ 20%, LTCG 112A @ 12.5%) is taxed separately at those rates, not at slab rates.

---

## Filing sequence (recommended)

1. File **Form 67** (FTC claim) separately on the portal first — needed before ITR-2 submission
2. Pay **SAT** (if any) and note challan details
3. On IT portal → e-Filing → File Income Tax Return → ITR-2 → Online mode
4. Fill schedules in order: S → OS → CG → FSI → TR → FA → TDS → Tax Payments
5. Validate (fix all Category A errors; Category B are warnings)
6. Preview Part B-TI and Part B-TTI
7. Submit → e-Verify (Aadhaar OTP preferred; instant)

---

## Reference files

- `references/fa_a3_csv_template.md` — Detailed CSV column spec and Python generation script
- `references/quarterly_stcg_calculator.md` — Step-by-step Table F computation with Python

See these files for deeper detail on specific topics. Start with SKILL.md; read references only when the user is stuck on that specific issue.
