# Thailand Housing Price Data

Clean, analysis-ready CSVs on Thai residential property — the data behind
the charts at [baanscope.com](https://baanscope.com/market). Two families:

1. **Official price indexes** — tidied exports of the Bank of Thailand and
   BIS series, republished because their portals are hard to link or script.
2. **Bangkok off-plan pipeline** — aggregates of what is actually being
   built, assembled by BaanScope. No official body publishes this.

## Official price indexes

| File | Series | Source | Coverage |
|---|---|---|---|
| `data/condoBkk.csv` | Bangkok condominium price index (2011=100) | Bank of Thailand RPPI (EC_EI_008_S4) | 2011–present, monthly |
| `data/townhouseBkk.csv` | Bangkok townhouse price index | Bank of Thailand RPPI | 2011–present, monthly |
| `data/sdhBkk.csv` | Bangkok single-detached-house price index | Bank of Thailand RPPI | 2011–present, monthly |
| `data/rppiBkk.csv` | Bangkok all-residential price index | Bank of Thailand RPPI | 2011–present, monthly |
| `data/rppiNationwide.csv` | Thailand nationwide residential price index | Bank of Thailand RPPI | 2011–present, monthly |
| `data/fredNominal.csv` | Bangkok detached houses, nominal (2010=100) | BIS via FRED (QTHN628BIS) | 1991–present, quarterly |
| `data/fredReal.csv` | Bangkok detached houses, inflation-adjusted | BIS via FRED (QTHR628BIS) | 1991–present, quarterly |

Format: `period,value` with a 3-line comment header (`#`) carrying source
and retrieval date. Two headline facts inside: Bangkok condo prices are up
~109% since 2011 while detached houses are up ~41%; and over 35 years,
nominal Bangkok house prices rose ~255% but only ~50% after inflation.

## Bangkok off-plan pipeline

Aggregate cuts of every off-plan and under-construction project from
Thailand's nine largest listed residential developers (Sansiri, AP Thai,
Supalai, Origin, Noble, Pruksa, AssetWise, SC Asset, Land & Houses) in the
Bangkok Metropolitan Region. Sources are re-checked roughly every 2 days.

| File | Rows | Contents |
|---|---|---|
| `data/bangkok-offplan/districts.csv` | 81 districts | Projects, published units, condo share, median entry price, median ฿/m², median government-appraised land value |
| `data/bangkok-offplan/developers.csv` | 9 developers | Pipeline size, districts covered, published units, median entry price, median construction progress |
| `data/bangkok-offplan/completion-wave.csv` | 6 years | Projects, published units and property mix by stated completion year |

Plain CSV, header row, no comment lines — provenance lives here and in the
JSON versions rather than inside the files, so they load into pandas or a
spreadsheet without options.

**Snapshot taken 2026-08-01.** These files go stale between refreshes; the
live versions, a column-by-column dictionary and JSON equivalents (with
source, licence and caveats in the envelope) are at
[baanscope.com/data](https://baanscope.com/data).

What the snapshot says today: 187 active projects across 81 districts and
68,218 published units, of which 117 projects (52,600 units) are due to
hand over in 2026–28. Median asking prices run from ฿26,000 to ฿197,000
per m² depending on the district.

### Read this before using the numbers

- **These are asking prices, not sale prices.** Thailand has no public
  transaction registry. Every price is what a developer published, and
  units routinely sell below it.
- **Unit counts are an undercount.** Not every developer publishes a total,
  so each file carries a `units_known_for` column — use it as the
  denominator rather than assuming the project count.
- **Small groups have no price stats.** Median price columns are empty
  where a group has fewer than 3 projects, because with one or two a
  "median" is just that project's price relabelled. 55 of the 81 districts
  fall below that line.
- **This is not the whole market.** Nine listed developers, off-plan and
  under-construction, Bangkok Metropolitan Region. No resale, no small
  developers, no other provinces.

## Why this exists

The Bank of Thailand publishes its series through a statistics portal that
is hard to link, script, or cite. The off-plan pipeline nobody publishes at
all — Thailand has no MLS and no open record of what is being built. These
files are tidied exports with stable URLs. Interactive charts, a
district-level supply monitor, and a tracked census of every active project
live at [baanscope.com](https://baanscope.com).

## Licence & attribution

The official index statistics are public data from the Bank of Thailand and
BIS/FRED — credit them as the primary sources. This compilation, and the
off-plan pipeline aggregates, are released under CC BY 4.0:

> Data: BaanScope (https://baanscope.com/data), CC BY 4.0

Index files are refreshed roughly monthly as BOT publishes; the off-plan
snapshot is refreshed on demand — take the live files from
[baanscope.com/data](https://baanscope.com/data) if freshness matters.
