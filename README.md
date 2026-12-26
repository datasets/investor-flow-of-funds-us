<a className="gh-badge" href="https://datahub.io/core/investor-flow-of-funds-us"><img src="https://badgen.net/badge/icon/View%20on%20datahub.io/orange?icon=https://datahub.io/datahub-cube-badge-icon.svg&label&scale=1.25" alt="badge" /></a>

US-listed exchange-traded funds (ETFs) took in about $1.5 trillion of new money in 2025, up from $500 billion in 2020. Money flowing into ETFs each month from January 2020 to May 2026, and for some weeks from July 2022 to July 2026, in total and split into US and world shares, from the Investment Company Institute.

**No longer updated:** this is a frozen snapshot captured on 1 August 2026. ICI's statistics site now refuses automated downloads, so the monthly refresh was stopped.

**Corrected on 26 December 2026.** Until then the figures sat under the wrong column names and the page called them mutual fund flows. If you downloaded the files earlier: the old `Total Equity` column held the total for all ETFs, `World Equity` held all share funds, `Total Bond` held US share funds and `Municipal Bond` held world share funds. There are no bond figures in this snapshot.

## Data

- `data/monthly.csv`: one row per month, January 2020 to May 2026.
- `data/weekly.csv`: one row per week, July 2022 to July 2026, with long gaps: April 2024, August 2024 to August 2025, and mid-October 2025 to May 2026.

All figures are millions of US dollars, not adjusted for inflation: the value of new ETF shares issued less shares redeemed (ICI calls this net issuance). A negative figure means more money left than came in.

- `Total`: all ETFs, including bond, mixed and commodity funds.
- `Total Equity`: ETFs that hold shares; the sum of the next two columns, give or take rounding.
- `Domestic Equity`: ETFs that hold US shares.
- `World Equity`: ETFs that hold shares of the rest of the world.
- `Hybrid`, `Total Bond`, `Taxable Bond`, `Municipal Bond`: empty. ICI publishes these, but this snapshot did not capture them.

Weekly figures are ICI's estimates; the monthly figures are actual totals. Mutual funds are not included.

## How the columns were checked

The yearly sums match the ETF net issuance in ICI's yearly [Fact Book](https://www.icifactbook.org/): $935 billion in 2021, $609 billion in 2022 and $597 billion in 2023 for all ETFs, and $519 billion, $317 billion and $319 billion for US share funds.

## Preparation

`scripts/process.py` read ICI's yearly ETF spreadsheets. It needs access to ici.org, which now refuses scripts, so it no longer runs.

## Source and licence

Source: Investment Company Institute (ICI), [Estimated ETF Net Issuance](https://www.ici.org/research/stats/etf_flows).

This Data Package is licensed by its maintainers under the [Public Domain Dedication and License (PDDL)](http://opendatacommons.org/licenses/pddl/1.0/).
