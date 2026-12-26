<a className="gh-badge" href="https://datahub.io/core/investor-flow-of-funds-us"><img src="https://badgen.net/badge/icon/View%20on%20datahub.io/orange?icon=https://datahub.io/datahub-cube-badge-icon.svg&label&scale=1.25" alt="badge" /></a>

US-listed exchange-traded funds (ETFs) took in about $1.5 trillion of new money in 2025, up from $500 billion in 2020. Money flowing into ETFs each month from January 2020 to May 2026, and for some weeks from July 2022 to July 2026, in total and split into US and world shares, from the Investment Company Institute.

**No longer updated:** this is a frozen snapshot captured on 1 August 2026. ICI's statistics site now refuses automated downloads, so the monthly refresh was stopped.

**Corrected on 26 December 2026.** Until then the ETF figures sat under the wrong column names and the page called them mutual fund flows. If you downloaded the files between March and December 2026: the old `Total Equity` column held the total for all ETFs, `World Equity` held all share funds, `Total Bond` held US share funds and `Municipal Bond` held world share funds. Files from December 2024 to early March 2026 mixed two series: rows with every column filled in are mutual fund flows, correctly labelled; rows with an empty `Total` are ETF flows with the same wrong names. There are no bond figures in this snapshot.

## Data

- `data/monthly.csv`: one row per month, January 2020 to May 2026.
- `data/weekly.csv`: one row per week, July 2022 to July 2026, with long gaps: April 2024, August 2024 to August 2025, and mid-October 2025 to May 2026.

All figures are millions of US dollars, not adjusted for inflation: the value of new ETF shares issued less shares redeemed, including reinvested dividends (ICI calls this net issuance). A negative figure means more money left than came in.

- `Total`: all ETFs, including bond, mixed and commodity funds.
- `Total Equity`: ETFs that hold shares; the sum of the next two columns, give or take rounding.
- `Domestic Equity`: ETFs that hold US shares.
- `World Equity`: ETFs that hold shares from other countries or from around the world (ICI's "global/international" group).
- `Hybrid`, `Total Bond`, `Taxable Bond`, `Municipal Bond`: empty. ICI publishes these, but this snapshot did not capture them.

Weekly figures are ICI's estimates; the monthly figures are actual totals. Mutual funds are not included.

## How the columns were checked

We did not have ICI's original spreadsheets to compare with, because its site refuses scripts. Instead we made two checks:

- **Adding up:** in every row of both files, `Domestic Equity` plus `World Equity` equals `Total Equity`, to within $1 million of rounding.
- **Published totals:** we compared the figures with ICI's own, as quoted in web search results. The yearly sums agree to within about $1 billion:

| $ billion | 2021 | 2022 | 2023 | 2024 | 2025 |
|---|---|---|---|---|---|
| `Total` | 935 | 609 | 597 | 1,145 (ICI: 1.1 trillion) | 1,468 (ICI: 1.5 trillion) |
| `Domestic Equity` | 519 | 317 | 319 | 743 | 708 |
| `World Equity` | 211 | 101 (ICI: 100) | 83 | 97 | 248 |

For the weekly file we found ICI's figures for three weeks. For those ending 24 September and 1 October 2025 all four columns match, to within $2 million. For the one ending 18 June 2024 the US and world figures match; the total here is -$4.6 billion, against the -$4.85 billion ICI first published.

The totals for all ETFs in May 2026 ($183 billion) and January to May 2026 ($795 billion) match too.

Not checked against ICI's own numbers: the 2020 figures (we found no yearly total from ICI; other trackers put 2020 at $499 billion and $504 billion, against $501 billion here), the 2026 split into US and world, most single months, and the other weeks. ICI revises its figures, so single months and weeks can differ a little from what it shows now.

## Preparation

`scripts/process.py` read ICI's yearly ETF spreadsheets. It needs access to ici.org, which now refuses scripts, so it no longer runs.

## Source and licence

Source: Investment Company Institute (ICI), [Estimated ETF Net Issuance](https://www.ici.org/research/stats/etf_flows).

This Data Package is licensed by its maintainers under the [Public Domain Dedication and License (PDDL)](http://opendatacommons.org/licenses/pddl/1.0/).
