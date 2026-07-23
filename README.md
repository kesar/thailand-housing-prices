# Thailand Housing Price Data

Clean, analysis-ready CSV versions of Thailand's official residential
property price statistics — the data behind the charts at
[baanscope.com/market](https://baanscope.com/market).

## Files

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

## Why this exists

The Bank of Thailand publishes these series through a statistics portal
that is hard to link, script, or cite. These files are tidied exports with
stable URLs. Interactive charts, a district-level supply monitor, and a
tracked census of every active project from Thailand's nine largest listed
developers live at [baanscope.com](https://baanscope.com/market).

## Licence & attribution

The underlying statistics are public data from the Bank of Thailand and
BIS/FRED — credit them as the primary sources. This compilation is
released under CC BY 4.0: cite **BaanScope (baanscope.com)** when you use
these files. Refreshed roughly monthly as BOT publishes.
