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
### Energy brief: Saturday 12 December 2026

**Curves and signals** (futures from Yahoo Finance; carry is the annualised slope between the 2nd and
4th listed contracts, the same definition as the backtest)

| | Front month | 12th month | Curve | Carry vs 5-year norm for December | Long only when backwardated | Carry long-short |
|---|---|---|---|---|---|---|
| WTI crude oil | $77.20 (Jan 2027) | $69.42 | backwardation (+11.2%) | +8.7% | long | long |
| RBOB gasoline | $2.356 (Jan 2027) | $2.100 | contango (-54.4%) | -8.1% | flat | short |
| Heating oil / ULSD | $3.219 (Jan 2027) | $2.876 | backwardation (+16.9%) | +0.9% | long | short |
| Natural gas | $3.97 (Jan 2027) | $4.04 | backwardation (+188.1%) | +187.0% | long | long |

**Spot** (EIA, as of 08 Dec 2026). Brent trades $17.15 above WTI.

| | Price | 1 week | 1 month |
|---|---|---|---|
| WTI | $84.21 | -2.9% | -10.8% |
| Brent | $101.36 | +3.1% | +3.6% |

**Cushing crude stocks** (EIA weekly, 04 Dec 2026): 24.5 million barrels,
-0.5 million on the week, vs 26.4 million on average for this week over the past five years.

**Headlines**

- [ESTIMATED OIL PRICE ROLLBACK⛽📉

Effective Tuesday, December 15, 2026, oil companies will implement a fuel price adjustments in pump prices nationwide.

Here are the estimated price decreases per liter:

#AllYouNeedToKnow](https://news.google.com/rss/articles/CBMi3wFBVV95cUxOdzh5UjM1Ylc3alNxQnZySzc4XzRaVXgzMkVEN3NSSDMxVVdTN1NkUjJNWXl4QXdtLWsxSEFqZjlqZWNhTnEycl83YVNPZ2p1X201eEpaaFpZNlg2cmZKN1FWTGZ3SEF2aUc5cjNVUWhhdnlSbEJMTEZwelh6QllmSTh6UUZTZVlPX2NBamJmeFdyWk11S2Ewc1VPSG40Wnc2Y1JUSlE3Q2Vwejl6MDlUZ3lhR3BxcEY3dkRya0t0WDU1SU80RlVhSlNfdEdqSldXQWxHM2xqWDI3TTJ0ZVVN?oc=5) (Facebook)
- [Why Netanyahu's Exit Sent Oil Prices Tumbling, And How It Could Help Indian Markets On Monday](https://news.google.com/rss/articles/CBMi0AFBVV95cUxNeVlmLUhkb1ZxeGZ2eTRYVm1zaTJrRVRoeWxNMWo0WlJXd1JQNWdyQmgyNEozN3puV1dSNXZvWGxaMWl4YjBjVWY1bU5PQzByMjBhR1pwM1BoaGF3Rzlya1pLNjYxUnVVOHJYNlBwODdnZlBmRzNGRk5pOU8wQkhaSElYNzZuUHQ4dm9NOGRocWhhTHZlM2RiYWN2RWlhWG5LTkJmSEJTbF9DNS14b2JWTmFiZmYzRHdRM21CTzFuTVU1UXd2X1UxbDRuckxBMDM10gHYAUFVX3lxTE91blJ6ZDJDTXRFSWE2azRndFhweGhHZXhwd1UwYTBWa2JVZDlIMVo2TGRkOEZ0UUkxaTJFbl9MT3dud283TjNvZHRfMmgwZHRLZ0FISXZUOU16Ml9GWjNYekl3N19YNF9XQzZXX05sVUdQeFZlamNoVzZGX2l2UXRHNEJpQjBrOFhCd3FPR2JGbmFpV3p5NFlhR09yQ21sOHIwNF9zeXQzd3AyTG1ZVWRESjk1WVNWZHE0YlVMbWtkcVYwNFNFR0ZWRTl4djZQMWZwZUdrWFEwTA?oc=5) (NDTV Profit)
- [Oil prices plunge 6% amid supply concerns and weaker demand outlook](https://news.google.com/rss/articles/CBMiTEFVX3lxTE1TbnVMcE5rdktPajA1cERPM1NzdTJzV2JlWmdNZXdzc3hLSUJ3TTcxSEhaajBncXlsSndyc1BJMm1TOFNESWJob0hOWkI?oc=5) (سانا)
- [Oil Prices Plunge More Than 5% As Supply Glut Fears And Geopolitical Developments Weigh On Markets](https://news.google.com/rss/articles/CBMiuwFBVV95cUxNQkpSc25mbFNaSHZ1eWZhb1FzdlR5dXI4cVB1Zm5FWFltUEREaFJON19IRV80MGtrTnJrUHM2X29vZmZQYUJjN2I1aGsxemJoYTlIRU5QN1pnd0N2UVBQSEZMTnZ5amZfaHZXSzJpblNWVURBODdtQkwzcW1WUnVDRXpkaVhIem0zd3hrN0loSUoyUURaRzQ3N1ItOGNjcXZ4SW5ObUdhdmZxalR2bklFX3BrNzZ3dF9FeGtF?oc=5) (Arise News)
- [Why Crude Oil Prices Fell To lowest levels Since August? What It Means For India](https://news.google.com/rss/articles/CBMizAFBVV95cUxOMExyM1hUbXJPWlZmcEVIcEExWG5hbEdZWlJPRGt2LTJkZGJrVzNaTHhpeWEwZ1hhSGpwSXo0YnY2QzlKcjh0VmtHWGpORWF1UHg1UEdVa2xaSUcydkwzWEdXcTdPb2FudkpWYXlmamM0VmQycDBzeEF5V1lwcms0S3VXV2p4Z2tpOTNMMEw3TjdQWGNrYnk2REs3Z29kNTNiWTdDV25DUHVIOHNJM2VMcUtObDFVNW5DOGZ5YTZIeVVwZlp2UHp4OFdwSU7SAdIBQVVfeXFMTlQxR2xjSXFfUXV3b0pMZWw5S21sOTRKOHdQenN3TW94N09MS0V5Q0ZJNmJFdE95eGtXSlRkYTZOM0ViRnFoZnpGLVlSbWxYeXJrMS1jamh6RTFVOUM1dEEyaFNYbTN0TFpLeXpuYUo0dm1oLTFiVVRNQ0M1NnN2cjdkbFN0eFVLNnBBVlJzTkZRSjNCMEJDNmtHaWNQdVBrRkRLYkpqLS10MHhwc1VpUUJlTFJGYkdyZllNQy1nNmxYNl82NHgtdWsyejB3WWc0UUFB?oc=5) (ETV Bharat)
- [Global Oil Prices Decline Ahead Of EPRA Fuel Price Review](https://news.google.com/rss/articles/CBMiakFVX3lxTFBTdUlfejIwTHVKZ1dHLTMtMmxmNldZMktzcm1QSEhTTE9jemJ0QkR5S2VwcWJGOEJ6blVxS1VxU3VVOWRFbTRhNG92WWI4UHVMbEF0V0xQSlNXV1BxV2gyZ3k0SVpKTjJYZWc?oc=5) (The Kenya Times)
- [Oil prices drop to lowest level in months](https://news.google.com/rss/articles/CBMipAFBVV95cUxNaG45UTlUZ2VuNXI1dEt0Z0Rvc1pwdmlxX2JyWm9HWDYxZzhYZDM3ZHV6cFVvejdCeTJHNEdrc0VzbGhTcW5JbWRIcDA1NVN1U1d0MlQ4b3JfWTEwRkU1MmJfTThIeWtzbE1Hc0xsb08tOHlxdDJkb01VVDJucEt2ZlJhVHMtNjZub1FOeHFHamNubjZfU3oxX1JxaXpkVG50Q1IwMdIBWkFVX3lxTFBHRTQ5ODVvNGNZMTJxUUxkV0ZpVnpPaUdpc0tfQjg1SUs0WWJsTzYtbWhmakFTOGhuQ2dzcGVkNlpEQ01EaFJoZ2NfTzREYzRHVFJPX0NSV1k4UQ?oc=5) (Oman Observer)
- [Oil Prices Fall as New Israeli Government Eases Risk of Unilateral Iran Attack](https://news.google.com/rss/articles/CBMiigJBVV95cUxNUmFvaDdRTF84VkZBU3h3NkNVdEk3cGFlX1FydEZ4d29wV0FmWFR6Nm1XUTVnZy1yekxucklPWVlFLXVIYjNSUWZFUktYdjNpN09oSTNobjJmbGlzVUZVYzZiMi1QMnBZaFhISHpxcDg3Unl3OWZ4aGQtVEpmN0dZZUdobzd5Y2pMOE81NDktZlN4aThjMGRiV2RGMzhwUlVzUUlVNkNnTml1Q2RQMkpTTjlTUlVKM09uNUx6NDRhNWJtWWZwQm1OZU5YeTlxbzluQ3FpelhQaDNvVlVSbUtBN0l4dFZLNnJqakk2eHlia1hfcmlsSnBlT0lzcjhFdm5oeEc1cWFHOTlFUQ?oc=5) (Haaretz)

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
