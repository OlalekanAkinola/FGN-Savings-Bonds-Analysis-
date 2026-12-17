# FGN Savings Bonds Analysis — December 2026 Offer

## Overview

This project analyses the Federal Government of Nigeria (FGN) Savings Bond offer dated **16 December 2026**. It compares the 2-year and 3-year securities through:

- Contractual cash-flow schedules
- Discounted cash-flow valuation
- Comparable market-yield valuation
- Yield sensitivity analysis
- Macaulay duration, modified duration and convexity

The aim is to show the trade-off between coupon income, maturity and interest-rate risk using a transparent Excel model.

> This is an educational research model. It is not investment advice, an offer to buy or sell securities, or an executable market quotation.

---

## Research question

How do the 2-year and 3-year FGN Savings Bonds compare when their contractual cash flows are valued at their coupon rates and at selected comparable FGN market yields?

---

## Offer terms

| Item | 2-year FGN Savings Bond | 3-year FGN Savings Bond |
|---|---:|---:|
| Settlement date | 16 December 2026 | 16 December 2026 |
| Maturity date | 16 December 2028 | 16 December 2029 |
| Annual coupon rate | 13.905% | 14.905% |
| Coupon frequency | Quarterly | Quarterly |
| Example face value | ₦1,000,000 | ₦1,000,000 |
| Quarterly coupon on ₦1m | ₦34,762.50 | ₦37,262.50 |
| Total nominal coupons over the term | ₦278,100 | ₦447,150 |

Model assumptions:

- Minimum investment: ₦5,000
- Maximum investment: ₦50,000,000
- Unit denomination: ₦1,000
- Principal repayment: bullet repayment at maturity
- Coupon reinvestment: not assumed
- Compounding convention: nominal annual yield ÷ 4

---

## Valuation approach

Each quarterly coupon and the final principal repayment is discounted to the settlement date:

\[
P = \sum_{t=1}^{n}\frac{CF_t}{(1+r_q)^t}
\]

Where:

- \(P\) = bond price
- \(CF_t\) = quarterly cash flow in period \(t\)
- \(r_q\) = quarterly discount rate
- \(n\) = total number of quarterly periods

### Base case

The base case sets each discount rate equal to its contractual coupon rate. This produces a par value of **₦1,000,000** for both bonds.

### Comparable market-yield scenario

The model then uses selected comparable FGN benchmark yields:

| Measure | 2-year | 3-year |
|---|---:|---:|
| Coupon rate | 13.905% | 14.905% |
| Comparable benchmark yield | 16.29% | 16.68% |
| Model value | ₦959,975.92 | ₦958,761.53 |
| Price as % of par | 96.00% | 95.88% |
| Discount to ₦1m par | ₦40,024.08 | ₦41,238.47 |

Because the selected required yields are above the contractual coupons, the present values of the cash flows are below par.

---

## Yield sensitivity

The model applies yield shocks from **−200 basis points to +200 basis points** around the selected benchmark yields.

| Yield shock | 2-year value | 3-year value |
|---:|---:|---:|
| −200 bps | ₦993,403.79 | ₦1,005,381.64 |
| −100 bps | ₦976,516.05 | ₦981,731.72 |
| Base benchmark | ₦959,975.92 | ₦958,761.53 |
| +100 bps | ₦943,775.29 | ₦936,449.35 |
| +200 bps | ₦927,906.29 | ₦914,774.23 |

The relationship is inverse: when required yields rise, the present value of the fixed cash flows falls.

---

## Interest-rate risk

| Risk measure | 2-year bond | 3-year bond |
|---|---:|---:|
| Macaulay duration | 1.7746 | 2.4596 |
| Modified duration | 1.7052 | 2.3611 |
| Convexity | 3.5365 | 6.8625 |
| Approx. price change after +1% yield move | −1.69% | −2.33% |
| Approx. price change after −1% yield move | +1.72% | +2.40% |

### Key finding

The 3-year bond offers the higher contractual coupon and more total nominal coupon income. However, it has higher modified duration and convexity, so its value is more sensitive to a change in required yields than the 2-year bond.

---

## Workbook structure

| Worksheet | Purpose |
|---|---|
| Executive Summary | Decision summary, valuation comparison and observations |
| Assumptions | Investment, contractual and valuation inputs |
| 2Y Bond Cash Flows | Quarterly cash flows and discounted present values for the 2-year bond |
| 3Y Bond Cash Flows | Quarterly cash flows and discounted present values for the 3-year bond |
| Bond Valuation | Base case, market-yield valuation and sensitivity table |
| Bond Risk Analysis | Duration, modified duration and convexity calculations |
| Market Data & Sources | Comparable yield inputs and source note |
| Chart Data | Data feeding the workbook charts |

---

## How to use the model

1. Open the Excel workbook.
2. Go to the Assumptions sheet.
3. Change the investment amount or selected market-yield assumptions.
4. Review the revised price outputs in Bond Valuation.
5. Review the effect on duration and convexity in Bond Risk Analysis.
6. Use the Executive Summary sheet to compare the two tenors.

---

## Source note

Comparable FGN market-yield inputs are drawn from the model’s stated FMDA Weekly Research Report reference dated 9 November 2026, reflecting market observations for 6 November 2026. The figures are model assumptions for valuation, not official secondary-market quotations or tradeable prices.

---

## Author

**Olalekan Akinola, FMVA®**  
Investment and market research  
[Portfolio](https://lekanakinola.com/) · [Fixed-income study](https://lekanakinola.com/fgn-savings-bonds/)
