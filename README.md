# Replication of Gormsen & Jensen (2024), "Conditional Risk"

This project replicates the U.S. results of Gormsen & Jensen (2024), *Conditional Risk*, using public data. The paper's question: how much of the CAPM alpha of the major equity factors disappears once we account for time variation in market betas (**conditional risk**)?

## Files

| File | Contents |
|---|---|
| `GormsenJensen2024.pdf` | The paper |
| `Replication_GormsenJensen2024.ipynb` | Full replication: code, tables, figures and discussion |
| `data/` | Raw data, downloaded automatically when the notebook runs |
| `README.md` | This file |

**To run:** open the notebook with the Python 3.11 kernel ("Python 3") and run all cells. It downloads the data on first run, which needs internet access, and then caches it in `data/`. Required packages are `numpy`, `pandas`, `statsmodels`, `matplotlib`, `openpyxl` (≥ 3.1.5) and `xlrd`.

---

## 1. Method (as in the paper)

Under the conditional CAPM, an asset's expected return is

E[rᶦ] = β̃·E[rᵐ] + cov(βₜ, Eₜ[rᵐ] − b·varₜ(rᵐ))

The second term is **conditional risk**. It is positive when an asset's beta is high when the equity premium is high (*market timing*) or when market variance is low (*volatility timing*).

The empirical steps:

1. **Conditional equity premium Eₜ:** the Kelly & Pruitt (2013) three-pass regression filter applied to the log book-to-market of Ken French's 100 size×B/M portfolios.
2. **Conditional variance varₜ:** monthly realized variance from daily market returns, forecast with an AR(1).
3. **Conditional betas βₜ:** 60-month betas, known at the start of each month.
4. **Main regression (paper's eq. 35), for each factor:**
   rᶦ = α + a₁rᴹ + a₂rᴹEₜ + a₃rᴹvarₜ + a₄rᴹβₜ + ε
   **Compensation for conditional risk** = CAPM alpha − conditional alpha.
5. **Test assets:** HML, RMW, CMA, UMD, BAB and the tangency portfolio (TAN) of the market and these five factors.
6. **Samples:** 1964–2022 (full) and 1996–2022 (post-1996).

## 2. What was done

### Data (all public)
- **Ken French's website:** the five Fama–French factors, momentum, daily market returns, and the 100 size×B/M portfolios with their B/M values
- **AQR:** the U.S. Betting-Against-Beta factor
- **Shiller's website:** the dividend–price ratio and 10-year yield, used as instruments for the Boguth et al. full-IV method

### Notebook sections

| Section | Paper item | Status |
|---|---|---|
| 1 | Table 1: theoretical upper bounds | Exact replication. The first row of Panel A in the paper looks like a typo: its values are half of what the formula gives. |
| 3 | Table 2 (USA row), Figures 1 & 3, managed-market Sharpe ratio | Replicated |
| 5 | Table 3, Panels A & B: main result | Replicated |
| 6 | Table 5: market vs. volatility timing | Replicated (signs comparable; magnitudes depend on an unstated scaling) |
| 7 | Table 6: rolling betas on Eₜ and varₜ | Replicated |
| 8 | Table 7: Lewellen–Nagel short-window method | Replicated |
| 9 | Table 8: Boguth et al. proxy and IV methods | Replicated |
| 10 | Paper-method variant (robustness) | Added: Fama–French (1992) betas and Ken French's December-based B/M |
| — | Table 3 Panel C, Table 4, Figure 4 (global/countries); Tables 9–10 | **Not replicated** (need Compustat Global / WRDS) |

### Approximations forced by public data
1. **Betas.** The paper averages 60-month betas of individual stocks (CRSP) into factor betas, which it calls lagged-component betas. Without stock-level data, I used each factor's own rolling 60-month beta. As in the paper, BAB's beta is held constant.
2. **Book-to-market inputs** for the Kelly–Pruitt filter were built from Ken French's portfolio-level B/M, rolled forward monthly with portfolio returns.
3. **Data vintage.** Ken French and AQR have revised historical data since the paper was written.

## 3. Results

### Main result: alpha explained by conditional risk (% per year)

| | HML | RMW | CMA | UMD | BAB | TAN |
|---|---|---|---|---|---|---|
| CAPM alpha 1964–2022, replication | 4.68 | 3.95 | 4.66 | 8.60 | 10.02 | 4.94 |
| CAPM alpha 1964–2022, paper | 4.58 | 3.95 | 4.70 | 8.63 | 9.99 | 4.97 |
| **Full sample**, baseline | 0.77 | 0.72 | 0.74 | 1.97 | 1.54 | 0.83 |
| **Full sample**, paper-method variant | 0.87 | 0.24 | 0.61 | 0.14 | 1.09 | 0.39 |
| **Full sample**, paper | 1.25 | 0.38 | 0.90 | 0.58 | 1.04 | 0.73 |
| **Post-1996**, baseline | 2.14 | 1.71 | 1.71 | 2.23 | 2.26 | 1.14 |
| **Post-1996**, paper-method variant | 1.45 | 0.65 | 0.76 | 0.20 | 0.85 | 0.15 |
| **Post-1996**, paper | 2.02 | 0.68 | 1.82 | 2.05 | 1.24 | 1.47 |

Average absolute gap to the paper: the baseline is 0.50 (full sample) and 0.46 (post-1996); the paper-method variant is 0.27 and 0.87.

### What is consistent with the paper
- Controlling for conditional risk **lowers the alpha of every factor**, in every sample and every specification.
- The effect is **largest for value (HML)** and **much larger after 1996**. After 1996, conditional risk explains about 80% of HML's alpha (paper: 83%).
- The equity premium estimate is volatile (~0.4%/month) and essentially **uncorrelated with market variance**, the key premise that lets market and volatility timing reinforce each other.
- Scaling the market position by the price of risk roughly **doubles the Sharpe ratio** (0.42 → 0.71; paper 0.34 → 0.68).
- The Lewellen–Nagel method gives nearly the same HML numbers as the paper (80% vs 83% post-1996; 46% vs 49% full sample).
- The **conditional CAPM is still rejected**: the tangency portfolio keeps a highly significant alpha.

### What differs
- Factor-by-factor magnitudes, especially **momentum**. Its result depends heavily on the B/M input, and the sign is opposite to the paper's in the Table 8 methods.
- Section 10 shows that the **beta method barely matters** for factor-level betas. The **book-to-market input to the Kelly–Pruitt filter drives most of the differences**: the baseline fits the paper's post-1996 panel better, and the paper-method variant fits the full sample better.

## 4. What is needed to get closer to the paper

Exact numbers would need stock-level data, available only through **WRDS** with a university login. Even then, expect results within a few tenths of a percentage point, not identical values, because of data revisions and details the paper doesn't specify.

### From WRDS (requires school access)

| Dataset | WRDS table | Variables | Importance |
|---|---|---|---|
| CRSP monthly stock file | `crsp.msf` + `crsp.msenames` | permno, date, ret, shrout, prc, shrcd, exchcd (1959–2022) | **High**: the paper's stock-level betas |
| Compustat Fundamentals Annual | `comp.funda` | gvkey, datadate, seq, ceq, at, lt, pstk, pstkrv, pstkl, txditc, txdb, itcb, revt, cogs, xsga, xint (1958–2022) | **High**: B/M from firm data, and rebuilding RMW and CMA |
| CRSP–Compustat link table | `crsp.ccmxpf_linktable` | gvkey, lpermno, linktype, linkprim, linkdt, linkenddt | **Required** to use Compustat |
| CRSP delisting returns | `crsp.msedelist` | permno, dlstdt, dlret | Low: small correction |

How to get access:
1. Register at <https://wrds-www.wharton.upenn.edu/register> with your school email (student account; approval takes 1–3 days).
2. Download the tables through the WRDS web interface (**Get Data**), or with the `wrds` Python package:

```python
# pip install wrds   (run in your own terminal or Jupyter: it asks for your password and Duo approval)
import wrds
db = wrds.Connection(wrds_username="your_username")
db.create_pgpass_file()

crsp = db.raw_sql("""
    select a.permno, a.date, a.ret, a.shrout, a.prc, b.shrcd, b.exchcd
    from crsp.msf a join crsp.msenames b
      on a.permno = b.permno and a.date between b.namedt and b.nameendt
    where a.date between '1959-01-01' and '2022-12-31'
      and b.shrcd in (10, 11) and b.exchcd in (1, 2, 3)
""", date_cols=["date"])
dl = db.raw_sql("select permno, dlstdt, dlret from crsp.msedelist", date_cols=["dlstdt"])
comp = db.raw_sql("""
    select gvkey, datadate, seq, ceq, at, lt, pstk, pstkrv, pstkl,
           txditc, txdb, itcb, revt, cogs, xsga, xint
    from comp.funda
    where indfmt='INDL' and datafmt='STD' and popsrc='D' and consol='C'
      and datadate between '1958-01-01' and '2022-12-31'
""", date_cols=["datadate"])
link = db.raw_sql("""
    select gvkey, lpermno as permno, linktype, linkprim, linkdt, linkenddt
    from crsp.ccmxpf_linktable
    where linktype in ('LU','LC') and linkprim in ('P','C')
""", date_cols=["linkdt", "linkenddt"])

for name, df in [("crsp_msf", crsp), ("crsp_delist", dl), ("comp_funda", comp), ("ccm_link", link)]:
    df.to_parquet(f"data/{name}.parquet")
```

3. Save the files in `data/`. **Do not share the raw WRDS data publicly**; this is a license restriction.

**Priority:** if you can only get one, get the **CRSP monthly file**. Compustat plus the link table gives the full match to the paper's method.

### Free (no WRDS; can be downloaded automatically)
- Ken French's **historical book equity** (Davis–Fama–French), which fills Compustat's thin early coverage
- Ken French's **NYSE breakpoints**, to rebuild factors with the same cutoffs
- *Optional:* FRED series `MICH` (Michigan inflation expectations) for the CAPE comparison in Figure 1

### Only for the global results (optional, large effort)
- Compustat Global prices and fundamentals (`comp.g_secm`, `comp.g_funda`) and exchange rates (`comp.g_exrt_mth`). These are not included in every university subscription.

## 5. Next steps once WRDS data is available
1. Estimate 60-month betas for every stock, then average them into each factor's beta (the paper's lagged-component betas).
2. Build firm-level book equity and monthly B/M for the 100 size×B/M portfolios and re-run the Kelly–Pruitt filter.
3. Re-run Tables 3, 5, 7 and 8 as a third version alongside the existing results (nothing will be overwritten).

## Reference
Gormsen, N. J., and C. S. Jensen (2024). *Conditional Risk*. Working paper, University of Chicago / Bocconi University.
