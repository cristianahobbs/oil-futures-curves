# oil-futures-curves

[![tests](https://github.com/cristianahobbs/oil-futures-curves/actions/workflows/tests.yml/badge.svg)](https://github.com/cristianahobbs/oil-futures-curves/actions/workflows/tests.yml)
[![daily brief](https://github.com/cristianahobbs/oil-futures-curves/actions/workflows/daily.yml/badge.svg)](https://github.com/cristianahobbs/oil-futures-curves/actions/workflows/daily.yml)

What does the shape of the oil futures curve tell you, and what does it cost you as an investor?

This repo tracks the futures curves for WTI crude, RBOB gasoline, heating oil (ULSD) and natural gas.
It has three parts:

1. **A daily brief.** Every weekday evening a GitHub Action pulls today's curves, spot prices, Cushing
   stocks and energy headlines, and updates the section below.
2. **A carry backtest.** Does a backwardated curve predict returns, and can you trade on it?
   Tested on daily data from 2008 to 2024.
3. **A case study of 20 April 2020**, the day WTI settled at −$37.63.

There is also a [Streamlit app](#curve-explorer-app) for looking at the curve on any date since the 1980s.

**Key terms.** A futures curve is the price of the same commodity for delivery in different months.
- **Contango:** later months cost more. The usual state when supply is plentiful and storage costs money.
- **Backwardation:** later months cost less. The usual state when supply is tight.

## Today

<!-- today:start -->
### Energy brief: Thursday 17 December 2026

**Curves and signals** (futures from Yahoo Finance; carry is the annualised slope between the 2nd and
4th listed contracts, the same definition as the backtest)

| | Front month | 12th month | Curve | Carry vs 5-year norm for December | Long only when backwardated | Carry long-short |
|---|---|---|---|---|---|---|
| WTI crude oil | $79.44 (Jan 2027) | $70.81 | backwardation (+10.3%) | +7.8% | long | long |
| RBOB gasoline | $2.438 (Jan 2027) | $2.141 | contango (-49.4%) | -3.1% | flat | short |
| Heating oil / ULSD | $3.291 (Jan 2027) | $2.887 | backwardation (+17.8%) | +1.8% | long | short |
| Natural gas | $3.95 (Jan 2027) | $3.96 | backwardation (+203.6%) | +202.5% | long | long |

**Spot** (EIA, as of 15 Dec 2026). Brent trades $5.60 above WTI.

| | Price | 1 week | 1 month |
|---|---|---|---|
| WTI | $77.73 | -7.7% | -15.5% |
| Brent | $83.33 | -17.8% | -12.4% |

**Cushing crude stocks** (EIA weekly, 11 Dec 2026): 24.2 million barrels,
-0.3 million on the week, vs 27.0 million on average for this week over the past five years.

**Headlines**

- [(MARKET ANALYSIS) Oil prices extend on the prior day's rebound amid ongoing Middle East tensions and following weekly inventory data](https://news.google.com/rss/articles/CBMi-AFBVV95cUxOVTh6S1RGTVVfVS14b2xDRkpSdXRMWUhlTzBrM2k3VFoyTFlETFhmSUM5WkNRVE1kVFlPTHBmMGo0RWpnQ2RibHp2V2FGOUV2VjE0N2hyNWpGWEdPWW5wZmxmeUpPNWF0NnU4dF9CdzJfeGQtVi1TejcxNHFhZzlzMGdfU3g1M3dna1dYSHB3MUo3ZEUwTFJleWVnODViTndONEhsTHYxQ3BQb25zQThNM0NKWWlwZ3BpY3A3T1ZWVGVoc3U0X3VrOXNrSXQ4QnlTZXFZV0lfMmZnNWlpemNYR0NJcTdCS25BdUo4Nk52MWdtclNGYlNFcQ?oc=5) (Newsquawk)
- [Revival in oil prices, Treasury yields could push Indian bonds to look for direction](https://news.google.com/rss/articles/CBMi6AFBVV95cUxNWmhvMEZrTUVQVTV3RHE0a1BJdy12TTZlRUJSNUNGMGw2Q3AzUy1feDVUY2paQXNPaTlPYU80eEg3ZFNVZHhVSnVkdWNzdl9md0pVdVFMV3NqZ0NFWkt6ZnpsYnhXSDZabmFqNE1fRzBfRWVtdDhjeXFVakVMMGtTRlRLQW9vNWQ0WWZ1Y0wyWUNFRVpPdHM3Wmc1aDY3ekh5LUdDVmJaVHVSa1hRN1gwYnRKdXVSMlRSS1hjVFBCUmxwNmg3TXZGVXNCMjgtVVFya1luZlJMQ3VwM1gwVkRIdW1ycERwQm5W?oc=5) (TradingView)
- [Oil prices rise as Middle East tanker attacks revive supply concerns](https://news.google.com/rss/articles/CBMi4AFBVV95cUxPZDB1RmxNS2ZtVTJOb1Z5QVQxS28tdmZEVVZ5SVIyWTQtQUlPSDkzem9uTURkNUk1eGxlaFVxN1V1TFRnMFNkLTQtRE9wOWtJUzVsNUtyeE1pQjgxYnlYUGN6bkR1RWVvYzBadGtEek9NWTVXUUl4QmcxMFRXelZSM1ZkTk02cndIam83UTlLaEZfanpmV0FFazI2VFNjSHlhSk0wWVpFY0dYUzFsUHhxS3RGV3Y0TVVLTXBObGdGdWRRRzNINWRuellsTHM1N3BxbGdVMHkwWGpNYkNoelgwc9IB5gFBVV95cUxNLTFYX0xQNmd2VFRyM3VKN2h1Y2MzdDYwbzY5cFNnRW03d2M3c0FGcTR0cGtQamVUenJtODhrNkx3dFFMTm1sNWhqZjRfUy1zTFYzVEFOMUo0YVNxeHp1UHNOU3FWSU5wb1htd29fSk1TdEphVXhkMm9icDBHenZ5ek1HRm5zMWNrbHhzLVRRYnhSc1cwU2I3NzNCeERmLWpweXhTSWxtMnpFWmxoYVFUNmhDOFpIWTVaN1hvVjdwR0NXWFo4Z1p3M3lKUVRBWXh3ck9kRjZ6VXlHU0xxcHI0Rno1WXR0dw?oc=5) (The Economic Times)
- [Ringgit Faces Fresh Pressure As Rising Oil Prices Lift US Dollar](https://news.google.com/rss/articles/CBMirgFBVV95cUxQWGYxYmFVREJBQmpsRGVnSWpnNDRKQllJSE9VZDhKRm44T2RITVJpT3BGaXN3MDltdGdXd09uTmQ1aVhJS3RRU09vZXRZNFRvQWl6Mm5MWS1xTlM1OFhyMXBEUkhMMFBDd0NNNDIxRHFYRUNkV0JmSS1YeDE0VUgxWUdmNUMyR0F2b0c1dUU4ZzBPQ0JycGZ2LVJ0aWNfa1FWYmNZYmhNQk5pbEt1aHc?oc=5) (BusinessToday Malaysia)
- [Oil Prices Rose As Strait Of Hormuz Risks Came Back](https://news.google.com/rss/articles/CBMihwFBVV95cUxOeDk0YkdzeThzNTI1SEJiVm43NlFaR3ZhRVM1a1BlalFiQWhCbkY3VUtZTFRabjQ5eV9xZkNRaUl3dEFWT21aTFQtSHVxVzlDUGdMZzY5YUIxY3Mtd2swTE9BSVNrc2ZXSjU5YkxocEtKZXdOZGpld200enNhQ0FWT1JvYTRLS00?oc=5) (Finimize)
- [Dallas Fed Survey: Oil Producers Face Mounting Constraints on Growth in 2027](https://news.google.com/rss/articles/CBMijAFBVV95cUxOV2NNZExUMV9oYTl1cTFZNzVFTFEwWi1ISHF1VjJENld2OXpvdGZVQnFucnVUUVBnX3lRbnp4d0xXWGlCdE5pNklHZ0pTcXR3c2lja2E0M2JCSlhvU2VQSU1yakFoOUpGNm5IMVZuMkNaWG9lT3ZYZTREajVPWGQtUDN0SGdBX0h2dlFCLQ?oc=5) (Hart Energy)
- [U.S. refineries likely to slow down next year, lifting pump prices, Phillips 66 CEO says](https://news.google.com/rss/articles/CBMirwFBVV95cUxPN1NGQkF0amxSUENJMnF2a01XOGdiSjJSZ3lzcDR6Vm95MXJ6c010RUQ4STJHQVB2ay1sMjl4NW1CQUZsTTBUQmpsMm9QUTRCZjBfb05GallORDB1RkRVeGo5WVpvS1R5Nm1pcFhpd0xRcDVjYUQ5VFJJLU1jLVRZaFNWV3REM0g4NEJLQkxZNWhqek9sWmMtWmxZZFczaFBTQzRtREdSUmJSMGJ4U29F?oc=5) (Seeking Alpha)
- [Oil Prices Today: Brent Crude Holds Above $86 After 3% Rally As Tanker Attacks Raise Supply Concerns](https://news.google.com/rss/articles/CBMi2AFBVV95cUxPRmQ3amhxYnJZWlBvOEtvV0ZGd0xVTUp2bE1YN2VxdzhTS3BtUURZQmphSWp5cXJzN2JXOGpPd0ZneXJod29yZl93RjdDS3Q1Q1p2cUZjSmhCVVM2TlVZeHJmWHIwejNFVW53R3hjRnZReEN1eVdfSXl5aHFfSzNnVEJUNGdjdmthRmJkRDRXTnNDTGMtdmZRTGM0SHV3amNDTXZsOFp5N01CUVdwekxseElwVlpsZjdIVHlHQTFQOTJBaFAtWGhoRkFNRWREV3VpQXI2RHoxLXXSAeABQVVfeXFMUDFfUWNBNUx1cDFyQWpUTXh2VUVtRXFJeGVWWGJDTkZVLURieFRESE1uMzVvc3owdnlTRElGX2hxN2NiVENEUlRMM0dJRll2bzJJQm1BRWVPNGo5TlhjUkgxNVpMMzhzS21kZ3VwOEFwNzV3VDVPZlE2NzV6MjJTZm52SWlKdFd1M3p2S2tLaXg1bHlPcE8zTnpla05Kd2VKMGJ1b0hXeHFJcFVMNXYtYU9vSnFRWm5sUndFN3ZraHRvRmVBcXpEZ1dlZC1oTFBROVpOa0pWTHlsM0hRdWphc3I?oc=5) (NDTV Profit)

**From EIA**

- [In-state refineries supply most of the transportation fuels consumed in Alaska](https://www.eia.gov/todayinenergy/detail.php?id=68605)
- [Without any operating refineries, Arizona's fuel market depends on interstate deliveries](https://www.eia.gov/todayinenergy/detail.php?id=68604)
- [Pacific Northwest refineries supply transportation fuel across the West Coast](https://www.eia.gov/todayinenergy/detail.php?id=68584)

<sub>Signals follow the rules tested in this repo. The backtest shows they are weak, so treat them as
a description of the curve, not a recommendation. Not investment advice.</sub>

[Previous briefs](docs/daily/)
<!-- today:end -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/charts/live_curves-dark.png">
  <img alt="Today's futures curves for WTI, gasoline, heating oil and natural gas by delivery month" src="docs/charts/live_curves.png">
</picture>

## Findings

<!-- findings:start -->
**What owning oil through futures actually earned.** Anything that holds futures (most oil and gas ETFs and ETCs) earns the futures return, not the price change. In contango every roll sells the cheap expiring contract and buys a dearer one.

| | Front-month price, per year | Holding rolled futures, per year | Difference (roll yield) |
|---|---|---|---|
| WTI crude oil | -1.1% | -8.8% | -7.7% |
| RBOB gasoline | +0.4% | +3.6% | +3.1% |
| Heating oil / ULSD | -0.3% | -0.3% | -0.0% |
| Natural gas | -8.8% | -29.8% | -21.0% |

**Carry strategies.** Backtest 2008-01 to 2024-03, daily data, monthly rebalancing, second-month contracts, net of costs, excess of cash. Generated by `python main.py`; raw numbers are in [`output/`](output/).

| | Long-only, all four | Long only when backwardated | Carry long-short | Carry long-short, seasonally adjusted |
|---|---|---|---|---|
| Annual return | -6.4% | -1.1% | -1.8% | 1.9% |
| Volatility | 30.3% | 16.4% | 13.6% | 13.1% |
| Sharpe | -0.07 | 0.01 | -0.06 | 0.21 |
| t-stat (Newey-West) | -0.26 | 0.03 | -0.37 | 0.90 |
| Max drawdown | -93.6% | -55.3% | -59.8% | -42.4% |
| Worst month | -38.4% | -24.3% | -16.1% | -17.4% |
| Annual turnover | 0.9x | 2.2x | 6.5x | 7.2x |

**By commodity.** Does a backwardated curve at month-end predict next month's return?

| | Share of months backwardated | Next-month return, backwardated | Next-month return, contango | Sharpe, always long | Sharpe, long only when backwardated |
|---|---|---|---|---|---|
| WTI crude oil | 40% | +1.3% | -1.1% | -0.02 | 0.33 |
| RBOB gasoline | 61% | -0.4% | +2.9% | 0.28 | -0.12 |
| Heating oil / ULSD | 41% | +1.2% | -0.1% | 0.16 | 0.26 |
| Natural gas | 22% | -4.9% | -1.2% | -0.52 | -0.49 |

Historical simulation, not investment advice.
<!-- findings:end -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/charts/equity-dark.png">
  <img alt="Growth of $1 for each carry strategy and a long-only energy basket, with drawdowns, 2008 to 2024" src="docs/charts/equity.png">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/charts/predictive-dark.png">
  <img alt="Average next-month return after backwardated and contango month-ends for each commodity" src="docs/charts/predictive.png">
</picture>

**What this means for an investor:**

- **Holding oil through futures has been expensive.** Contango made the rolled WTI position lose about
  8 points a year more than the price itself fell. Natural gas was much worse. Before buying a
  commodity ETF or ETC, check the curve. If it's in steep contango, the price has to rise just for you
  to break even.
- **Backwardation is a mildly useful signal for crude and heating oil, not a strategy on its own.**
  Holding WTI only while its curve was backwardated raised its Sharpe ratio from about 0 to 0.3.
  Across all four commodities the effect is not statistically significant.
- **Gasoline and natural gas curves are seasonal.** Gasoline costs more for summer delivery and gas
  for winter. The raw slope of those curves mostly measures the calendar, which is why carry pointed
  the wrong way for them. Comparing today's slope with the usual slope for the same month (the
  "seasonally adjusted" strategy) fixes some of this.

## 20 April 2020: when oil cost less than nothing

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/charts/april_2020-dark.png">
  <img alt="Front and second-month WTI futures in spring 2020, with the front contract falling to minus 37.63 dollars on 20 April, above a chart of Cushing crude stocks rising to 65 million barrels" src="docs/charts/april_2020.png">
</picture>

On 2 January 2020 the WTI curve was almost flat, at around $61 for each of the first four months.
Then COVID-19 lockdowns cut demand while production kept flowing, and the extra crude had to be stored.
WTI futures are settled by physical delivery at Cushing, Oklahoma. Crude stocks there rose from
**37.2 million barrels** at the end of February to **65.4 million** by 1 May.

The May contract expired on 21 April. Anyone still holding it then had to take delivery of oil at
Cushing, and with storage almost full, almost nobody could. On 20 April, holders sold at any price,
and the contract settled at **−$37.63**, down from $18.27 the previous day. The June contract settled
at **$20.43** the same day, $58 above May. The problem was in one contract and one location, not the
oil market as a whole.

The case study shows two lessons for investors:

- **Which contract you hold matters.** A position in the front-month contract lost 306% of its value
  in one day; it ended the day owing money. A position in the second month lost 58% from 1 March to
  20 April, which was painful but never negative. This is why the backtest holds the second contract
  and rolls before expiry. Commodity indices and ETFs follow similar rules.
- **The curve warned you.** By 20 April, the annualised slope between the 2nd and 4th contracts was
  about −200%: the market was charging heavily to store oil for later.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/charts/snapshots-dark.png">
  <img alt="WTI curves for contracts 1 to 4 on three dates: flat in July 2008, steep contango in April 2020, backwardation in March 2022" src="docs/charts/snapshots.png">
</picture>

## Method

| | |
|---|---|
| History | Daily NYMEX settlements for contracts 1–4 from the [EIA](https://www.eia.gov/dnav/pet/pet_pri_fut_s1_d.htm), cached in [`data/futures.csv`](data/futures.csv). EIA stopped publishing these on 5 April 2024, so the backtest ends in March 2024. |
| Today's curves | Last prices for each listed contract from Yahoo Finance, refreshed daily. |
| Spot and stocks | WTI and Brent spot prices, and weekly Cushing crude stocks, from the EIA. |
| Contract rolls | EIA labels contracts by position, not delivery month. [`curves.py`](curves.py) rebuilds each contract's expiry date from the exchange rules, so returns never mix two different contracts. A test checks that on predicted roll days the price gaps between contracts shift by one in over 80% of cases, against under 25% on other days. |
| Position | The second-month contract, rolled when it becomes the front month. It is never held into expiry. |
| Carry | Annualised slope between contracts 2 and 4: ln(C2 / C4) × 6. Positive means backwardation. |
| Seasonal adjustment | Carry minus its average for the same calendar month over the previous five years. Only past data is used. |
| Strategies | Rebalanced at each month-end and sized by inverse 60-day volatility. Long-short holds the two highest-carry commodities long and the two lowest short. |
| Costs | 5 bps per unit traded at rebalancing, plus 2 bps per roll. |

## Limitations

- Four commodities is a small universe. Published carry studies use 20 or more futures across energy,
  metals and agriculture, where carry works better because the commodities are less correlated.
- Returns are excess returns: they leave out the interest earned on collateral.
- EIA history stops in April 2024. Yahoo only covers contracts that are still trading, so the
  2024–2026 period can't be backtested from free data.
- The seasonal adjustment needs three years of history, so it starts later for gasoline (from 2008).

## Curve explorer app

```bash
pip install -r requirements.txt
streamlit run app.py
```

Pick a commodity and a date to see the first four contracts that day, labelled with their delivery
months. You can compare two dates, view today's full curve, or browse the month-end carry history.
Presets include the 2008 peak, April 2020 and March 2022.

## Run it

```bash
python main.py               # backtest and case study; rewrites the Findings section
python charts.py             # README charts
python update.py             # today's brief: live curves, spot, Cushing, headlines; rewrites Today
python -m unittest discover -s tests -v
```

| File | |
|---|---|
| [`data.py`](data.py) | EIA and Yahoo downloads with on-disk cache |
| [`curves.py`](curves.py) | Expiry calendar, roll-adjusted returns, carry, seasonal adjustment |
| [`strategy.py`](strategy.py) | Signals, monthly portfolio simulation with costs, statistics |
| [`main.py`](main.py) | Backtest, robustness checks, roll cost and 2020 case study; writes `output/` |
| [`update.py`](update.py) | Daily brief, run by [`.github/workflows/daily.yml`](.github/workflows/daily.yml) |
| [`app.py`](app.py) | Streamlit curve explorer |

Headlines link to their publishers through Google News. EIA articles are from
[Today in Energy](https://www.eia.gov/todayinenergy/). Nothing here is investment advice.

## References

- Koijen, R., Moskowitz, T., Pedersen, L. H. and Vrugt, E. (2018). Carry. *Journal of Financial Economics*.
- Gorton, G. and Rouwenhorst, K. G. (2006). Facts and Fantasies about Commodity Futures. *Financial Analysts Journal*.
- Erb, C. and Harvey, C. (2006). The Strategic and Tactical Value of Commodity Futures. *Financial Analysts Journal*.
