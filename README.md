# Replication of Gormsen & Jensen (2024), "Conditional Risk"

This project replicates the U.S. results of Gormsen & Jensen (2024), *Conditional Risk*, using public data. The paper's question: how much of the CAPM alpha of the major equity factors disappears once we account for time variation in market betas (**conditional risk**)?

## Files

| File | Contents |
|---|---|
| `GormsenJensen2024.pdf` | The paper |
| `Replication_GormsenJensen2024.ipynb` | Full replication: code, tables, figures and discussion |
| `data/` | Raw data, downloaded automatically when the notebook runs |
| `data/wrds/` | CRSP and Compustat exports from WRDS (not in git: the WRDS license forbids sharing them) |
| `README.md` | This file |

**To run:** open the notebook with the Python 3.11 kernel ("Python 3") and run all cells. It downloads the data on first run, which needs internet access, and then caches it in `data/`. Required packages are `numpy`, `pandas`, `statsmodels`, `matplotlib`, `openpyxl` (≥ 3.1.5), `xlrd` and `pyarrow`. Section 11 needs the WRDS files in `data/wrds/` and takes about 3 minutes.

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

### Data
Public (downloaded by the notebook):
- **Ken French's website:** the five Fama–French factors, momentum, daily market returns, and the 100 size×B/M portfolios with their B/M values
- **AQR:** the U.S. Betting-Against-Beta factor
- **Shiller's website:** the dividend–price ratio and 10-year yield, used as instruments for the Boguth et al. full-IV method

WRDS (Section 11 only, in `data/wrds/`): CRSP monthly stock file (CIZ) 1959–2022 and Compustat Fundamentals Annual 1958–2022, plus Davis–Fama–French historical book equity from Ken French.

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
| 11 | **WRDS version**: Tables 3, 5, 6, 8 with stock-level data | Added: lagged-component betas from CRSP stocks; Kelly–Pruitt input from rebuilt 100 size×B/M portfolios (**B/M part provisional**, see below) |
| — | Table 3 Panel C, Table 4, Figure 4 (global/countries); Tables 9–10 | **Not replicated** (need Compustat Global) |

### Approximations forced by public data
Section 11 replaces approximations 1 and 2 with stock-level data; Sections 3–10 keep them.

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
| **Full sample**, WRDS stock-level betas | 0.82 | 0.72 | 0.91 | 0.78 | 1.54 | 0.86 |
| **Full sample**, paper | 1.25 | 0.38 | 0.90 | 0.58 | 1.04 | 0.73 |
| **Post-1996**, baseline | 2.14 | 1.71 | 1.71 | 2.23 | 2.26 | 1.14 |
| **Post-1996**, paper-method variant | 1.45 | 0.65 | 0.76 | 0.20 | 0.85 | 0.15 |
| **Post-1996**, WRDS stock-level betas | 1.95 | 1.71 | 1.99 | 1.56 | 2.26 | 1.35 |
| **Post-1996**, paper | 2.02 | 0.68 | 1.82 | 2.05 | 1.24 | 1.47 |

Average absolute gap to the paper: the baseline is 0.50 (full sample) and 0.46 (post-1996); the paper-method variant is 0.27 and 0.87; the WRDS stock-level betas are **0.27 and 0.48**, the only version that is close in both samples. (RMW and BAB keep factor-level betas in all versions, which is why their WRDS values equal the baseline.)

### What is consistent with the paper
- Controlling for conditional risk **lowers the alpha of every factor**, in every sample and every specification.
- The effect is **largest for value (HML)** and **much larger after 1996**. After 1996, conditional risk explains about 80% of HML's alpha (paper: 83%).
- The equity premium estimate is volatile (~0.4%/month) and essentially **uncorrelated with market variance**, the key premise that lets market and volatility timing reinforce each other.
- Scaling the market position by the price of risk roughly **doubles the Sharpe ratio** (0.42 → 0.71; paper 0.34 → 0.68).
- The Lewellen–Nagel method gives nearly the same HML numbers as the paper (80% vs 83% post-1996; 46% vs 49% full sample).
- The **conditional CAPM is still rejected**: the tangency portfolio keeps a highly significant alpha.

### What the WRDS data changed (Section 11)
- **Stock-level (lagged-component) betas** cut the full-sample gap to the paper from 0.50 to 0.27 pp without hurting the post-1996 fit. Momentum's full-sample compensation falls from 1.97 to 0.78 pp (paper 0.58).
- **Table 8 (Boguth et al.) now matches the paper**, including momentum's sign. For example, post-1996 UMD fractions explained are 0.38 / 0.27 / 0.16 (paper 0.19 / 0.24 / 0.14).
- **Book-to-market from stock data is provisional.** The CRSP download lacks the share-type columns, so funds, REITs and ADRs stay in. Rebuilt NYSE B/M matches Ken French's breakpoints until about 1990, then runs too high (2015: 0.56 vs 0.42). The resulting equity premium is too volatile in the full sample, so it is not used for the headline numbers.

### What differs
- Factor-by-factor magnitudes, especially **momentum**. Its result depends heavily on the B/M input, and the sign is opposite to the paper's in the Table 8 methods.
- Section 10 shows that the **beta method barely matters** for factor-level betas. The **book-to-market input to the Kelly–Pruitt filter drives most of the differences**: the baseline fits the paper's post-1996 panel better, and the paper-method variant fits the full sample better.

## 4. Remaining data to finish the replication

The WRDS files in `data/wrds/` (CRSP monthly stock file in CIZ format, Compustat Fundamentals Annual) cover the stock-level betas. Two small re-downloads would finish the rest. The notebook detects the new columns and uses them automatically; just put the new files in `data/wrds/` and re-run.

| Re-download | Add these columns | What it fixes |
|---|---|---|
| CRSP Monthly Stock File (`crspq.wrds_msfv2_query`), 1959–2022 | `SecurityType`, `SecuritySubType`, `ShareType`, `USIncFlg`, `IssuerType` | The share-code 10/11 (common stock) filter. Makes the book-to-market input and the Kelly–Pruitt $E_t$ usable, and tightens the factor legs. |
| Compustat Fundamentals Annual (`comp.funda`), 1958–2022 | `REVT`, `COGS`, `XSGA`, `XINT` | Operating profitability, so RMW also gets a lagged-component beta. |

The CRSP/Compustat Merged link table is not in our WRDS subscription, so Compustat is linked to CRSP by CUSIP. About 81% (1964) to 96% (2022) of market value is matched. Davis–Fama–French historical book equity (free, from Ken French) fills gaps before 2001.

**Do not share the files in `data/wrds/` publicly**; this is a WRDS license restriction. They are excluded from git.

### Only for the global results (optional, large effort)
- Compustat Global prices and fundamentals (`comp.g_secm`, `comp.g_funda`) and exchange rates (`comp.g_exrt_mth`). These are not included in every university subscription.

## Reference
Gormsen, N. J., and C. S. Jensen (2024). *Conditional Risk*. Working paper, University of Chicago / Bocconi University.
