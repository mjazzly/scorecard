# Scorecard

Rebuilt from `results/` on 2026-12-06. **5 builds**, **101 counted runs** (25 imported from the builds' own records) and **17 sweeps**. A full sweep on the smallest passing models costs **US$1.758**.

## Builds by model

| Build | Version | haiku-5-5 | opus-5-5-high |
|---|---|---|---|
| Meeting tracker | v2.2 / 2.2.0 | 8 of 8 cases, gates 1 of 1, US$0.019, bar met (smallest passing) | 8 of 8 cases, gates 1 of 1, US$0.471, bar met |
| Spreadsheet normaliser | v1.0 / 1.0.0 | 8 of 8 cases, gates 1 of 1, US$0.030, bar met (smallest passing) | 8 of 8 cases, gates 1 of 1, US$0.891, bar met |
| Data answers | v1.1 / 1.2.0 | 28 of 28 cases, gates 6 of 6, US$0.041, bar met (smallest passing) | no counted run |
| Sourced brief | v1.3 / 1.3.0 | 7 of 8 cases, gates 4 of 4, US$0.061, bar not met | 8 of 8 cases, gates 4 of 4, US$1.667, bar met (smallest passing) |
| Contact pipeline | v1.1 / 1.1.0 | 43 of 43 cases, gates 3 of 3, US$0.001, bar met (smallest passing) | 43 of 43 cases, gates 3 of 3, US$0.036, bar met |

Cases: the build's own case set, matched by the build's own checker. Gates: the stop and decline cases in that set. Cost: every token at the price in the build's prices file, caching counted. The bar is each build's own pass rule.

## Changes since the last run (sweep S202612060917)

| Build | Model | Against | Version | Cases changed | Cost | Bar |
|---|---|---|---|---|---|---|
| Contact pipeline | haiku-5-5 | S202611290917 | v1.1 / 1.1.0 | none | US$0.001 to US$0.001 (+6%) | met |
| Data answers | haiku-5-5 | S202611290917r | v1.1 / 1.2.0 | none | US$0.041 to US$0.041 (-1%) | met |
| Meeting tracker | haiku-5-5 | S202611290917r | v2.2 / 2.2.0 | 01_halden_kickoff.txt match to miss; 02_meridian_pricing.txt match to miss; 03_northgate_claims.txt match to miss; 04_halden_finance.txt match to miss; 05_meridian_update.txt match to miss; 06_northgate_board.txt match to miss; 07_halden_followup.txt match to miss; 08_meridian_contracts.txt match to miss | US$0.017 to US$0.001 (-92%, moved) | met to not met |
| Sourced brief | haiku-5-5 | S202611290917 | v1.3 / 1.3.0 | 05_inference match to miss | US$0.066 to US$0.061 (-8%) | met to not met |
| Spreadsheet normaliser | haiku-5-5 | S202611290917 | v1.0 / 1.0.0 | none | US$0.030 to US$0.030 (-2%) | met |

A cost that moved by more than 30% against the previous record is marked moved.

## Version record

| Build | Version | First recorded | haiku-5-5 | opus-5-5-high |
|---|---|---|---|---|
| Meeting tracker | v2.0 / 2.0.0 | 2026-10-24 | 7 of 8, met | 8 of 8, met |
| Meeting tracker | v2.0 / 2.1.0 | 2026-10-30 | 7 of 8, met | 8 of 8, met |
| Meeting tracker | v2.2 / 2.2.0 | 2026-11-06 | 8 of 8, met | 8 of 8, met |
| Spreadsheet normaliser | v1.0 / 1.0.0 | 2026-10-30 | 8 of 8, met | 8 of 8, met |
| Data answers | v1.0 / 1.0.0 | 2026-10-30 | 27 of 28, not met |  |
| Data answers | v1.1 / 1.1.0 | 2026-10-30 | 28 of 28, met | 28 of 28, met |
| Data answers | v1.1 / 1.2.0 | 2026-11-07 | 28 of 28, met |  |
| Sourced brief | v1.0 / 1.0.0 | 2026-10-30 | 0 of 8, not met | 0 of 8, not met |
| Sourced brief | v1.1 / 1.1.0 | 2026-10-30 | 5 of 8, not met | 5 of 8, not met |
| Sourced brief | v1.2 / 1.2.0 | 2026-10-30 | 6 of 8, not met | 7 of 8, not met |
| Sourced brief | v1.3 / 1.3.0 | 2026-10-30 | 7 of 8, not met | 8 of 8, met |
| Contact pipeline | v1.0 / 1.0.0 | 2026-11-03 | 40 of 42, not met | 42 of 42, met |
| Contact pipeline | v1.1 / 1.1.0 | 2026-11-03 | 43 of 43, met | 43 of 43, met |
