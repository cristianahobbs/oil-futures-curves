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
### Energy brief: Friday 04 December 2026

**Curves and signals** (futures from Yahoo Finance; carry is the annualised slope between the 2nd and
4th listed contracts, the same definition as the backtest)

| | Front month | 12th month | Curve | Carry vs 5-year norm for December | Long only when backwardated | Carry long-short |
|---|---|---|---|---|---|---|
| WTI crude oil | $84.47 (Jan 2027) | $72.61 | backwardation (+17.5%) | +15.0% | long | long |
| RBOB gasoline | $2.513 (Jan 2027) | $2.259 | contango (-51.5%) | -5.2% | flat | short |
| Heating oil / ULSD | $3.583 (Jan 2027) | $3.061 | backwardation (+21.8%) | +5.8% | long | short |
| Natural gas | $3.69 (Jan 2027) | $3.90 | backwardation (+174.9%) | +173.7% | long | long |

**Spot** (EIA, as of 01 Dec 2026). Brent trades $11.56 above WTI.

| | Price | 1 week | 1 month |
|---|---|---|---|
| WTI | $86.72 | +5.4% | -19.4% |
| Brent | $98.28 | +7.1% | -18.2% |

**Cushing crude stocks** (EIA weekly, 27 Nov 2026): 25.0 million barrels,
-0.6 million on the week, vs 26.0 million on average for this week over the past five years.

**Headlines**

- [Truck stop company Pilot drove up California gas prices, state says](https://news.google.com/rss/articles/CBMigAFBVV95cUxPb09TMU9xbmZpV29Yd0I0V1UxNVZZOHFrT0dCeEhYTENxRHNZZHBDUG5fb0lZcnQwdThVMnVvZGtsdTlwY1ZhbTZEdHlSRGRSWkREbU9uYmZTRThqeXZtdTBsUE1ycXhmdE5HdHY3NHplZHlOYWV6YWNoYjY0Vi12QtIBhgFBVV95cUxNUVJrTjh6ZlVibjJSQzNNT1hNdGpqazBnaHYydVQ2MlYtaTRZekZBUWpLeUlDdkdPOVZoVzZYdm5oY1dJSVRPb3gyVThkMk1PRUdGR2taMHFpVm1ra0hwZy05cHFMWGVRRy1ISTJIQnFMcEFZNHVXUURRSVRJdWRTMjhrNVJLdw?oc=5) (NewsNation)
- [Oil prices volatile after Gulf tanker attacks](https://news.google.com/rss/articles/CBMie0FVX3lxTE9BVGRSRjVudkxWWlBoNFJWd1BDbGhZMEdLZnBHc3pGb3o0X3VDSUp3Q0x0TXdBeFNwSDZqVWJ1YkdWVi1ldXF4VEZDUG1sSmtJVGlkOGtBRndIU18wcmFSMmdpZ3ppLS1jN1NsenlsZGhxWENQcVBselFCRQ?oc=5) (Ticker News)
- [Oil Prices Rise Again After Tanker Mine Strikes Near Strait of Hormuz](https://news.google.com/rss/articles/CBMipwFBVV95cUxPNEFJMmZ0TjZLRkNSWnhnS1FIN1hwQjBsTXdkR2xIM1JFVENFUGlZV24yeVQyYWhWdzl4X3VkZGY0aHdVYW5kdXluemZYX1Q3aFJHSG5RS2VlUTRLMUU1ZkZVMjBOT2FpY29zMjlBcURUZEhpb24zQklkTExwVmxWU1RPQUx1dTVyRVhsTGxIaHpEdkNmaklZU1NOZ3ZiOWVkZnhuZU8wSQ?oc=5) (Around Prague)
- [Gas prices dip below $1 per litre in High River](https://news.google.com/rss/articles/CBMiiwFBVV95cUxQNHB4alJvcVhQaUhuU0xvbGt4MllfeHpiOGdCRFg1WlhySFJ0eGMwOGxHa3dZRlRtdVo0bjZadTVISjN2UC1fajdkUGRxOGhIdEtUTFk0ZXJncFJ6STk0WUJTSXpGYzVlN1U2dlNKY0dKQlNIQVJPZ1pic3V5N2l1Uy1WaXhCbG5JZXgw?oc=5) (HighRiverOnline)
- [⛽Experts are predicting that fuel prices will drop again.

#NewsForYou](https://news.google.com/rss/articles/CBMi0wFBVV95cUxOMklMVFlZelNvcEtXVEM2dmR6S1M5c2dOeGx5UldFVDR3OGhnUXNuZEt6NVFPSEk5dHJMbmFvaTRrYkI5RXBoMmtabVJhZ19fcjAyTDItS0VkWDFMN1JvNUpMa0VvV1NRWDBDMjRULXM4VEF2WE1hQTEtTk1MVHpmSjctS1FHVDNkZ0RuSVUtUTRaT0U1OUtvaUpSNnRNNXdzYldWT29xS2JKV0NHZGpZUW5iUUZ5UzB6OWdmY1Y0R085WUs3aVMtVE5qWHhCSXAzS1dn?oc=5) (Facebook)
- [Gold rallies as cryptocurrencies slump, oil prices slide (GLD:NYSEARCA)](https://news.google.com/rss/articles/CBMimAFBVV95cUxOYTVzbWVpSW9yYUlpUldrUUEzYXo2Q2hlME44VnQtV1dfS1ZlU0hONGRFek00QXFRMFVrUFVDZXk1M3g2aXBJNXZYRXlKbzV5UVdTcTVGSlk2NEkyaGlVdmU0Z1IxaHV0ZzlfWDRQTWFad3ROMnhSa3NHMGpaVFE1RGtYRlpJUm9WdkZKQkZUVUhhLXRIOGZTWQ?oc=5) (Seeking Alpha)
- [Russian Fuel Tankers Diverted After NJ Port Crackdown, Sherrill Says](https://news.google.com/rss/articles/CBMioAFBVV95cUxPQ1dLM2s0c1dIMkU4V3pULUpod3JSZDkzN1d6bzZnWjVWX2NwSVlkaTNyeElrUG9hTktlOTBvNWN1NTNLYWtNU2QtVjVMa2NjOXpKUHFOLVZKQ2Vpak5qSjNvNS1YYk5aVjRIS0RYWllaNVRtQ3NzcHFUamI1RVV4RGU0YTNjZ19fbzRwc0lsQ0dNcHItVFRLdXJWNDFtT20y?oc=5) (DailyVoice.com)
- [Oil Prices Fall After Three Days Amid Overproduction Concerns; WTI Down 3%](https://news.google.com/rss/articles/CBMibkFVX3lxTFBXdmFtS0hKUmZKQjNUaVNVejdrdVo1OVdmdkxENkZXeXEwd0xFZHIySjZfV2kyNFA1MENGdmFZTWppZVBMQ0FrcUhYN01FTUwxcnVWajB0ZjRGNzFMNXRTcF9BcjRacWtuNXRNQi1R?oc=5) (news.sbs.co.kr)

**From EIA**

- [Natural gas generation set summer record as renewables gained market share](https://www.eia.gov/todayinenergy/detail.php?id=68564)
- [Nevada relies on neighboring states for its transport fuels](https://www.eia.gov/todayinenergy/detail.php?id=68546)
- [Hawaii imports fuel to supplement its lone oil refinery](https://www.eia.gov/todayinenergy/detail.php?id=68545)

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
