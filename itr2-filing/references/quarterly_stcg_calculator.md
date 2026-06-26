# Table F — Quarterly STCG Calculator

## What is Table F?

Table F in Schedule CG is used to compute **234C interest** (advance tax deferment).
It requires you to break down your STCG by quarter for each applicable tax rate.

The total across all quarters must exactly equal the **BFLA figure** (Balance after set-off under
current year losses), not the gross STCG before set-offs.

## Quarter definitions

| Quarter | Dates covered |
|---|---|
| Q1 | Up to 15 June |
| Q2 | Up to 15 September |
| Q3 | Up to 15 December |
| Q4 | Up to 15 March |
| Q5 | 16–31 March (short quarter) |

## Step-by-step computation

### Step 1: Get tradewise P&L

From Zerodha: Reports → Tax P&L → Tradewise Exits (select FY 2025-26)
Export as Excel/CSV. Key columns: Symbol, ISIN, Exit Date, Buy Avg, Sell Avg, Qty, Realized P&L.

### Step 2: Assign each trade to a quarter

```python
import pandas as pd

def assign_quarter(exit_date):
    """Assign trade to Table F quarter based on exit date."""
    month = exit_date.month
    day = exit_date.day
    
    if month < 6 or (month == 6 and day <= 15):
        return "Q1"
    elif month < 9 or (month == 9 and day <= 15):
        return "Q2"
    elif month < 12 or (month == 12 and day <= 15):
        return "Q3"
    elif month < 3 or (month == 3 and day <= 15):
        return "Q4"
    else:  # March 16–31
        return "Q5"
```

### Step 3: Classify each trade

```python
EQUITY_ETF_ISINS = {
    # Add ISINs of equity ETFs (Nifty ETF, Bank Nifty ETF, Sector ETFs)
    # Example: "INF204KB17I0",  # METALIETF
}

NON_EQUITY_ISINS = {
    # Gold ETF, Silver ETF, Liquid ETF
    # Example: "INF200K01UD3",  # SILVERBEES
    #          "INF204KB14I7",  # LIQUIDCASE
}

def classify_stcg(row):
    """Return 'sec111A' or 'slab' based on asset type."""
    # If listed equity or equity ETF with STT → 111A
    # If non-equity ETF (gold, silver, liquid) → slab
    # Adjust logic based on your broker's data
    if row['asset_type'] == 'EQ' or row['ISIN'] in EQUITY_ETF_ISINS:
        return 'sec111A'
    else:
        return 'slab'
```

### Step 4: Sum by quarter and asset class

```python
df['quarter'] = df['exit_date'].apply(assign_quarter)
df['tax_class'] = df.apply(classify_stcg, axis=1)

quarterly = df.groupby(['quarter', 'tax_class'])['realized_pnl'].sum()
print(quarterly)
```

### Step 5: Apply the scaling formula

```python
def compute_table_f(quarterly_raw, bfla_target):
    """
    Scale positive quarters to sum to bfla_target.
    Negative quarters → 0.
    
    Returns dict: {quarter: scaled_value}
    """
    quarters = ['Q1', 'Q2', 'Q3', 'Q4', 'Q5']
    
    # Zero out negative quarters
    positive = {q: max(0, quarterly_raw.get(q, 0)) for q in quarters}
    positive_total = sum(positive.values())
    
    if positive_total == 0:
        # No positive quarters — all zero
        return {q: 0 for q in quarters}
    
    # Scale
    scale = bfla_target / positive_total
    scaled = {q: round(v * scale) for q, v in positive.items()}
    
    # Fix rounding residual (adjust last non-zero quarter)
    residual = bfla_target - sum(scaled.values())
    for q in reversed(quarters):
        if scaled[q] > 0:
            scaled[q] += residual
            break
    
    assert sum(scaled.values()) == bfla_target, "Scaling error!"
    return scaled
```

### Step 6: Enter in portal

Navigate to: Schedule CG → Table F

For each asset class row:
- Section 111A STCG: enter Q1–Q5 values from your computation
- Slab rate STCG: enter Q1–Q5 values

Verify the "Total" column shown by the portal equals your BFLA value.

## Example walkthrough (AY 2026-27)

**Raw quarterly 111A STCG from Zerodha:**

| Quarter | Raw P&L |
|---|---|
| Q1 (≤15 Jun 2025) | −₹7,528 |
| Q2 (≤15 Sep 2025) | +₹31,884 |
| Q3 (≤15 Dec 2025) | +₹1,85,225 |
| Q4 (≤15 Mar 2026) | −₹2,264 |
| Q5 (16–31 Mar 2026) | −₹32,285 |

**BFLA target (from Schedule BFLA):** ₹1,74,633

Positive quarters: Q2 (₹31,884) + Q3 (₹1,85,225) = ₹2,17,109
Scale factor: 1,74,633 ÷ 2,17,109 = 0.80432

| Quarter | Raw | After zeroing negatives | Scaled | Final |
|---|---|---|---|---|
| Q1 | −₹7,528 | ₹0 | ₹0 | **₹0** |
| Q2 | +₹31,884 | ₹31,884 | ₹25,646 | **₹25,646** |
| Q3 | +₹1,85,225 | ₹1,85,225 | ₹1,48,993 | **₹1,48,987** *(adjusted −6 for rounding)* |
| Q4 | −₹2,264 | ₹0 | ₹0 | **₹0** |
| Q5 | −₹32,285 | ₹0 | ₹0 | **₹0** |
| **Total** | | | | **₹1,74,633** ✓ |

**Slab rate STCG (LIQUIDCASE exits in Jan–Feb 2026 → all in Q4):**

| Quarter | Value |
|---|---|
| Q1–Q3, Q5 | ₹0 |
| Q4 | ₹19,691 |
| **Total** | **₹19,691** ✓ |

## Verification

After entering Table F, the portal recomputes 234C. Check that Category A validation errors
for Table F are resolved (they appear as "quarterly STCG does not match BFLA value").

If you see a mismatch, double-check:
1. Your BFLA figure (from Schedule BFLA, after set-offs — may differ from gross STCG)
2. Rounding in scaled values (off-by-one residual must be absorbed)
3. That you entered the correct asset class row (111A vs slab)
