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
### Energy brief: Monday 30 November 2026

**Curves and signals** (futures from Yahoo Finance; carry is the annualised slope between the 2nd and
4th listed contracts, the same definition as the backtest)

| | Front month | 12th month | Curve | Carry vs 5-year norm for November | Long only when backwardated | Carry long-short |
|---|---|---|---|---|---|---|
| WTI crude oil | $82.43 (Jan 2027) | $72.10 | backwardation (+15.5%) | +13.7% | long | long |
| RBOB gasoline | $2.415 (Dec 2026) | $2.264 | contango (-4.9%) | -0.1% | flat | short |
| Heating oil / ULSD | $3.632 (Dec 2026) | $3.100 | backwardation (+15.3%) | +5.8% | long | short |
| Natural gas | $3.41 (Jan 2027) | $3.90 | backwardation (+159.6%) | +90.4% | long | long |

**Spot** (EIA, as of 24 Nov 2026). Brent trades $9.56 above WTI.

| | Price | 1 week | 1 month |
|---|---|---|---|
| WTI | $82.24 | -8.1% | -25.0% |
| Brent | $91.80 | -1.2% | -28.4% |

**Cushing crude stocks** (EIA weekly, 20 Nov 2026): 25.6 million barrels,
-0.5 million on the week, vs 25.3 million on average for this week over the past five years.

**Headlines**

- [AAA reports Georgia Gas Prices Slide After Thanksgiving](https://news.google.com/rss/articles/CBMihAFBVV95cUxNTW5CUVgwckYybWtXcXpnb0VtaGU0WlM3NXExMTNPdTllam5GWDAtMmVvZWV0UENab1RPWmtONjA3NmpvZ3hzclhoanhock40RTA0aGtpNXJmYTJQQTU2bFJhSTN4UVJLNXpsTFFVeS1JSkU1cDNiQ0JxVzFWa2haXzVNMFY?oc=5) (WNEG Radio)
- [Average gasoline prices in Virginia have fallen in the last week: GasBuddy](https://news.google.com/rss/articles/CBMiugFBVV95cUxPbjhST0VUeU5UVVkwUE9qV0xXQkhoYVVMbTc0VXp3NVBVeGs3NXpZM2FiY0lMZFBEZXhJRUhjb21FQzBTUUFvNVQ4ZGlVYWI5NGV6V0RkZUs5NlpONldlTFpCQ05YLWltYS1zSkhoNmNXenNQdVVYV1hiZW9Rb25oRmhqRHJYblc2VmN3WE1zczlSQ3luS015c1IyYWFKbVFkZFdfODFIRmN4cjJUaExyZUEyTzdQdHZ5WXc?oc=5) (WJLA)
- [Washington gas prices retreat, but still among nation’s highest](https://news.google.com/rss/articles/CBMisAFBVV95cUxNSXJYU0hvcmhjUkcycjlrQk5veGZ4d0d3ZFlnYnhkaG43NllieEtGUjhsY1Zfdi1DNmxUR2cyN2RfMHhJeENZUkhib0dPdHFDN25SZ3NwRk9VcE8xbVoxWkIzam5jLXlJZHZDdkw4dFppOW93MUU0RlM4LWttbHBQa2NIUHFkcnQ2RXR4ekNkT3h1eV9oRXcxY0FqV0k2R3RqZFAxT0V0WUFkSFZhRWxPVA?oc=5) (Columbia Basin Herald)
- [Gas prices down nearly 9 cents a gallon in Wyoming in past week](https://news.google.com/rss/articles/CBMi7gFBVV95cUxOZHNtTHkxWVZuUFNwWDUxaFZzdVdpek9Fb2tLMml4N0V6enpPTktxUFJRY1d3bnozUDBKcUxnVk5IejBUZEFuX09MUnRzSFVYNkx4UTJUdEVKUUp6Z3BpcnItSGNrQ180dGdVYmt0X3Fia21DajFfZ3FiYjV5WTVacy0ybmpLQzJVM1dXcFRoVDRCUFoyemlTQUxud0R2dHdMcGFrU1laM0VLcDRYZkV6ckF2UEJSSkg4eDVZaE12Ul8zYVFsc3NrNzdlTE04MXl2OG4wTTlwaEMySHBOVE1lR2RXQnY1OHBLNW1Fa1JR?oc=5) (WyomingNews.com)
- [Georgia Gov. Brian Kemp extends gas tax suspension through Dec. 30](https://news.google.com/rss/articles/CBMiowFBVV95cUxNWUlSclFKYVp1d2FlVFZWaGE1a0tzdmFyZXluZjBKV1hpMEcxVlhxWnFtWElOOFhxZ3ZlVk5NaXZDRG1ZNUlCY2ZpYU04cWlRUGRPUVVaSGNWR3JvTUhJN3JFWmVSQ29Xd1ZfOVQ3Mnl3ejlIVlZtY29IdjQ1X0txOTk3SW16bTZKMHpjOXowVU40Y2FLRzZpUUEyS0paRUxyN0pZ?oc=5) (WTXL ABC 27 Tallahassee News)
- [Oil prices post first monthly loss since June despite Iran war supply risks](https://news.google.com/rss/articles/CBMiUkFVX3lxTE1EOWowaF9SS0lHeFlGOUZGamh5VUxaV1VZc19uWXE0ZzhvVC1CbkQyNkpCYXpqLUVnT0FQUmgtdVdiRi1jbG04el9QM3UtLVl0dWc?oc=5) (Iran International)
- [Gov. Kemp suspends Georgia gas tax for nearly rest of year day before prices were set to rise](https://news.google.com/rss/articles/CBMiiwJBVV95cUxPMWM2eURSQ1ptcDAzX3J1M2RIMnVmblUwMWhveXpHaFZQNkwxZkMzU0pXZGlZQko3Q0xNNDVuRkNMa05XbmdpNWZaeUh3Sm5iZUF0VEw4azBqbTlSWEgzeWZDclBLMHBDMGVXV0xxd0VLcmM4TnZCWlJlWW9fNFJrbUxyLWM4S2VWUTlEc1R6SWhJRHR1SDRaMnRwOElCQnhuSlJLQThNVHFUYXp4WS1RRXRKOVhIUjJIRVk1YmRpcHJrd2d4bk51NU5ncVNxTzJhd3NUenpzSmJ5dmRXUXdKMGw4WWV3dTNYblB5ZjFCenRGdFFxdkhLeEZOdE4wQVdVbzBuRTB3aGJTc0E?oc=5) (11Alive.com)
- [Minnesota Gas Prices Drop 18.6 Cents To $3.26 A Gallon](https://news.google.com/rss/articles/CBMiakFVX3lxTE1nYmVzRnVINXFhcXBXdXVHNmxvMk9GSTBUa0xGeG9XcmotQ2owaXhfNEFSbWtob1hFSS00SW8xTmlnOHpsV1djUVZxYk1aSjJkX1JiNk1ZUmZYMXhpcjhzQ0M4YVFUckVBcnc?oc=5) (KROC-AM)

**From EIA**

- [California is a large and changing fuel market](https://www.eia.gov/todayinenergy/detail.php?id=68544)
- [Global electricity generation more than doubled from 2000 to 2025](https://www.eia.gov/todayinenergy/detail.php?id=68525)
- [Almost 60% of primary energy used for electricity is lost to conversion and transmission](https://www.eia.gov/todayinenergy/detail.php?id=68504)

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
