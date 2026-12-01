# Fixtures

All inputs are frozen, synthetic and versioned. Expected values are asserted by
tests; they are never edited to make a test pass.

## Instruments

| Asset | Kind | Decimals | Lane |
| --- | --- | --- | --- |
| dEUR | Demo euro cash | 6 | Cash leg |
| tWETH | Test wrapped ETH | 18 | Spot |
| eFUND | Fictional euro short-duration bond fund unit | 6 | Fund |

## G01 — portfolio lifecycle

| Investor checkpoint | Spendable dEUR | Reserved dEUR | tWETH | eFUND |
| --- | --- | --- | --- | --- |
| Seed | 1,000.00 | 0.00 | 0 | 0 |
| Buy EUR 200 at EUR 2,000 per tWETH | 799.95 | 0.00 | 0.100000 | 0 |
| Request EUR 300 at indicative NAV EUR 100 | 499.95 | 300.00 | 0.100000 | 0 |
| Strike and settle at NAV EUR 96 | 499.95 | 0.00 | 0.100000 | 3.125000 |

Closing portfolio value at the fixture marks is EUR 999.95. The separate
redemption case (one unit at EUR 98) leaves EUR 597.95 spendable and 2.125000
units.

## P01 — Friday cutoff experiment

Calendar `LAB-UTC-1`: Friday 20 November 2026 and Monday 23 November 2026 are
dealing days; the weekend is closed. NAVs arrive at 17:00 UTC: Friday 96.00,
Monday 100.00 EUR.

| Order received Friday | Baseline, Friday 16:00 | Candidate, Friday 15:00 |
| --- | --- | --- |
| F-1450, 14:50 UTC | Friday, 3.125000 units | Friday, 3.125000 units |
| F-1530, 15:30 UTC | Friday, 3.125000 units | Monday, 3.000000 units |

Snapshots: Friday 17:01 baseline 1,400.00 spendable / 0.00 reserved / 6.250000
units; candidate 1,400.00 spendable / 300.00 reserved / 3.125000 units. Monday
17:01 baseline unchanged; candidate 1,400.00 spendable / 0.00 reserved /
6.125000 units.

Boundary cases: 14:59:59, 15:00:00 and 16:00:00 UTC on Friday must assign
Fri/Fri, Fri/Mon and Mon/Mon respectively. A closed Monday moves the candidate
order to Tuesday; a missing Monday NAV leaves it pending with cash reserved.

## Calendar and freshness

Weekend and fixture holidays are closed. Orders strictly before the cutoff
enter the current dealing day. Spot price sources older than 60 seconds are
refused; a waiting NAV accepts a newly issued record no older than 15 minutes
for its valuation date.

## Tagged fixture files

The frozen inputs move with the repository; these are the files behind the tables above,
linked at the current release tag `v1.2.1`:

- G01 portfolio and redemption cases: [`fixtures/g01`](https://github.com/SergeyGer/eurorollup-settlement-lab/tree/v1.2.1/fixtures/g01)
- P01 Friday cutoff experiment: [`fixtures/p01`](https://github.com/SergeyGer/eurorollup-settlement-lab/tree/v1.2.1/fixtures/p01)
- Calendars: [`fixtures/calendar`](https://github.com/SergeyGer/eurorollup-settlement-lab/tree/v1.2.1/fixtures/calendar)
- Instrument registry: [`fixtures/instruments.json`](https://github.com/SergeyGer/eurorollup-settlement-lab/blob/v1.2.1/fixtures/instruments.json)
- Policy Lab fixtures: [`fixtures/policy-lab`](https://github.com/SergeyGer/eurorollup-settlement-lab/tree/v1.2.1/fixtures/policy-lab)

Expected values are asserted by the test suite; the tables are the reader-facing summary,
not a second source of truth.
