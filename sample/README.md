# UFC Opening & Closing Odds — Kalshi, Polymarket, Pinnacle & 8 US Books (free sample)

**20 fights from 2020–2026**, cut from the full file: the same 177 columns, the rows copied byte for byte, and the props of the same fights. Only the number of fights differs.

| File | Content |
|---|---|
| `UFC_US_Opening_Closing_Odds_2020-2026_SAMPLE.csv` | 20 fights, 177 columns, semicolon-separated, UTF-8 with BOM |
| `UFC_US_Props_Opening_Closing_2020-2026_SAMPLE.csv` | 909 prop rows of the same fights, 13 columns |

1,746 prices in this sample, each with the time it was recorded.

## The 20 fights

| Date | Fight | Why it is here | Result | Sources, closing / opening ML | Prop rows |
|---|---|---|---|---:|---:|
| 9 May 2020 | Ryan Spann vs Sam Alvey | first fight of the file, the return of the UFC in May 2020 | Ryan Spann, S-DEC R3 | 2 / 0 | 9 |
| 11 Jul 2020 | Kamaru Usman vs Jorge Masvidal | UFC 251 welterweight title, before Pinnacle (US books only in 2020) | Kamaru Usman, U-DEC R5 | 3 / 0 | 18 |
| 16 Jan 2021 | Max Holloway vs Calvin Kattar | first event with Pinnacle, January 2021 | Max Holloway, U-DEC R5 | 4 / 1 | 26 |
| 24 Apr 2021 | Kamaru Usman vs Jorge Masvidal | UFC 261 welterweight title | Kamaru Usman, KO/TKO R2 | 4 / 1 | 27 |
| 10 Jul 2021 | Dustin Poirier vs Conor McGregor | UFC 264 McGregor trilogy, doctor's stoppage in round 1 | Dustin Poirier, TKO (doctor) R1 | 4 / 1 | 27 |
| 2 Jul 2022 | Alexander Volkanovski vs Max Holloway | UFC 276 featherweight title | Alexander Volkanovski, U-DEC R5 | 6 / 2 | 55 |
| 22 Oct 2022 | Charles Oliveira vs Islam Makhachev | UFC 280 lightweight title | Islam Makhachev, SUB R2 | 6 / 2 | 48 |
| 12 Nov 2022 | Israel Adesanya vs Alex Pereira | UFC 281 middleweight title, KO/TKO in round 5 | Alex Pereira, KO/TKO R5 | 5 / 2 | 49 |
| 11 Feb 2023 | Islam Makhachev vs Alexander Volkanovski | UFC 284 lightweight title | Islam Makhachev, U-DEC R5 | 4 / 2 | 34 |
| 4 Mar 2023 | Valentina Shevchenko vs Alexa Grasso | UFC 285 women's flyweight title, upset by submission | Alexa Grasso, SUB R4 | 5 / 2 | 46 |
| 18 Mar 2023 | Leon Edwards vs Kamaru Usman | UFC 286 welterweight title, majority decision | Leon Edwards, M-DEC R5 | 4 / 2 | 34 |
| 1 Jun 2024 | Islam Makhachev vs Dustin Poirier | UFC 302 lightweight title, 7 sources | Islam Makhachev, SUB R5 | 7 / 2 | 58 |
| 27 Jul 2024 | Leon Edwards vs Belal Muhammad | UFC 304 welterweight title | Belal Muhammad, U-DEC R5 | 7 / 2 | 58 |
| 14 Sep 2024 | Alexa Grasso vs Valentina Shevchenko | UFC 306 women's flyweight title | Valentina Shevchenko, U-DEC R5 | 7 / 2 | 58 |
| 26 Jul 2025 | Robert Whittaker vs Reinier de Ridder | split decision, 7 sources | Reinier de Ridder, S-DEC R5 | 7 / 2 | 29 |
| 27 Sep 2025 | Carlos Ulberg vs Dominick Reyes | first event with Pinnacle's yes/no props, September 2025 | Carlos Ulberg, KO/TKO R1 | 7 / 2 | 48 |
| 1 Nov 2025 | Steve Garcia vs David Onama | 8 sources at the close | Steve Garcia, KO/TKO R1 | 8 / 2 | 28 |
| 11 Jul 2026 | Conor McGregor vs Max Holloway | UFC 329, first event with Kalshi and Polymarket | Max Holloway, KO/TKO R1 | 10 / 2 | 98 |
| 14 Nov 2026 | Uroš Medić vs Kevin Holland | a draw, 9 sources at the close | Draw | 9 / 2 | 82 |
| 21 Nov 2026 | Jiří Procházka vs Navajo Stirling | last fight of the file, 21 November 2026 | Navajo Stirling, KO/TKO R2 | 8 / 2 | 77 |

*Sources*: out of 11, the books and prediction markets with a closing / opening moneyline on that fight.

## Licence

Sample: free to explore and evaluate.
Full product: single commercial user. Use the data as you wish, including the models, predictions and products you sell. Redistribution and resale of the files, or of the raw data in another format, are not permitted.

**This public sample is free. If you are evaluating a purchase, a short tailored sample is also free once we have agreed on the scope and the price: up to 25 fights, from a list of your choice or picked at random by me within the scope you describe.**

Questions: contact@oliviersportsdata.com

---

# README of the full product


One row per fight. 3,457 UFC fights of 286 events, from 2020-05-09 to 2026-11-21: every fight that took place, from the return of the UFC in May 2020 to the last event of November 2026.

For every book and every market, the opening price and the closing price where they exist, each with the time it was recorded. A second table holds the props: method of victory, how the fight ends, whether it goes the distance, and Pinnacle's yes/no props from September 2025.

| | |
|---|---|
| Fights | 3,457 |
| Events | 286 |
| Period | 2020-05-09 to 2026-11-21 |
| Books | Pinnacle · DraftKings · FanDuel · BetMGM · Caesars · BetRivers · theScore · Fanatics · Hard Rock |
| Prediction markets | Kalshi · Polymarket |
| Markets | Moneyline · Total rounds |
| Props | Method of victory · How the fight ends · Fight goes the distance (US books); yes/no props on the method, the distance and the rounds (Pinnacle, from September 2025) |
| Prices | 232,427 |
| Files | `UFC_US_Opening_Closing_Odds_2020-2026.csv` / `.xlsx` (177 columns) and `UFC_US_Props_Opening_Closing_2020-2026.csv` / `.xlsx` (113,051 rows) |

`fight_id`, `fighter_1_id` and `fighter_2_id` are the same keys as in our UFC Stats & Game Info file: join the two on `fight_id` for the full fight statistics.

```python
import pandas as pd
odds = pd.read_csv("UFC_US_Opening_Closing_Odds_2020-2026.csv", sep=";")
props = pd.read_csv("UFC_US_Props_Opening_Closing_2020-2026.csv", sep=";")
```

## Fights

| Year | Events | Fights |
|---|---:|---:|
| 2020 | 33 | 361 |
| 2021 | 43 | 509 |
| 2022 | 42 | 511 |
| 2023 | 43 | 520 |
| 2024 | 42 | 517 |
| 2025 | 42 | 520 |
| 2026 | 41 | 519 |

No Dana White's Contender Series and no Road to UFC tournament nights; cancelled bouts are not in the file.

## Columns

**Fight — 23 columns**

`fight_id`, `event_id`, `event_name`, `event_date`, `bout_order`, `card_segment`, `card_segment_start_utc`, `main_event`, `weight_class`, `gender`, `title_fight`, `title_type`, `scheduled_rounds`, `fighter_1_id`, `fighter_1`, `fighter_2_id`, `fighter_2`, `result_1`, `result_2`, `winner`, `method`, `end_round`, `end_time`

`fighter_1` / `fighter_2`: the same order in all our UFC files. `result_1`, `result_2`: W, L, D (draw) or NC (no contest). `card_segment_start_utc` is the start of that part of the card (Early Prelims, Prelims, Main Card), not the start of the fight.

**Odds — 14 columns per book and prediction market**, opening first, then closing:

```
{book}_ml_f1_open        {book}_ml_f1_close
{book}_ml_f2_open        {book}_ml_f2_close
{book}_ml_open_time      {book}_ml_close_time
{book}_total_line_open   {book}_total_line_close
{book}_total_over_open   {book}_total_over_close
{book}_total_under_open  {book}_total_under_close
{book}_total_open_time   {book}_total_close_time
```

`{book}` is `pinnacle`, `draftkings`, `fanduel`, `betmgm`, `caesars`, `betrivers`, `thescore`, `fanatics`, `hardrock`, `kalshi` or `polymarket`.

**Props — one row per fight, book, market and selection:** `fight_id, event_date, event_name, fighter_1, fighter_2, book, market, selection, fighter_side, open_price, open_time, close_price, close_time`. `fighter_side` is 1 or 2 when the selection belongs to a fighter.

### How to read it

**Prices are American odds**, as integers: `-150`, and `130` for +130.

**The total line is in rounds**: `2.5` is over or under two and a half rounds, the same line for over and under.

**The opening price is the first price recorded for the fight**, **the closing price the last price recorded before it.** Pinnacle's opening is a median 12.6 days before its closing. For the US books and the prediction markets, the opening price is the first line published for the selection, with the book that published it: it sits in that book's columns only, which is why their opening columns are thinner than their closing ones. When a book recorded a single price for the fight, it appears once, as the closing price.

**One time per book, market and phase.** The `_time` columns are ISO 8601 in UTC. Most closing prices of the US books come from snapshots of the market taken at the start of that part of the card: their time is the moment of the snapshot. The table compares each book's closing time with the start of the fight as announced:

| Book | Median closing time | Closing stamped more than 15 min before the fight |
|---|---:|---:|
| Pinnacle | 1 min before | 107 of 3,095 |
| DraftKings | 77 min before | 2,668 of 2,916 |
| FanDuel | 68 min before | 1,878 of 2,079 |
| BetMGM | 814 min before | 1,380 of 1,490 |
| Caesars | 57 min before | 1,289 of 1,520 |
| BetRivers | 146 min before | 1,817 of 1,991 |
| theScore | 41 min before | 508 of 584 |
| Fanatics | 49 min before | 397 of 473 |
| Hard Rock | 27 min before | 472 of 638 |
| Kalshi | 25 min before | 186 of 243 |
| Polymarket | 26 min before | 180 of 230 |

**Closing prices were checked against the market at the start of the fight.** Each closing moneyline of a US book or prediction market was compared with Pinnacle's closing moneyline on the same fight (or, without one, with the median of the other books) and left out when it was more than 0.05 away in no-vig implied probability: 979 prices, most of them snapshots taken long before the fight. Pinnacle itself was checked against the US books for gross errors only: none was found. 25 closing prices stamped more than 30 minutes after the announced start of the fight were left out, and 175 totals whose line cannot exist in the UFC (rounds are always x.5, from 0.5 to 4.5) were left empty, never corrected. An opening moneyline more than 0.25 away from the same book's closing price and more than 0.15 away from the other books' openings on the fight, in no-vig implied probability, was left out: 8 prices (Pinnacle 4, DraftKings 3, FanDuel 1), reversed or priced far from anything else on the fight. Prices that cannot exist were not used: a pair of prices (both fighters, or over and under) whose margin is below 1% or above 12% (Kalshi and Polymarket: below 0% or above 6%), or a moneyline beyond -10000: 150 pairs. A closing moneyline with one fighter priced only cannot be checked against the market and was not used either: 384 prices.

**Kalshi and Polymarket are prediction markets.** Their prices are written as American odds; their implied probabilities add up to about 1.

## Coverage

Share of fights with a closing moneyline, in %, rounded down (– means none):

| Year | Pinnacle | DraftKings | FanDuel | BetMGM | Caesars | BetRivers | theScore | Fanatics | Hard Rock | Kalshi | Polymarket |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 2020 | – | 86 | – | 62 | 70 | – | – | – | – | – | – |
| 2021 | 100 | 90 | – | 90 | 47 | – | – | – | – | – | – |
| 2022 | 100 | 80 | 72 | 14 | 4 | 75 | – | 35 | – | – | – |
| 2023 | 100 | 77 | 78 | 2 | – | 76 | – | – | – | – | – |
| 2024 | 100 | 81 | 77 | 35 | 54 | 76 | 48 | – | – | – | – |
| 2025 | 100 | 82 | 81 | 47 | 75 | 73 | 2 | 28 | 36 | – | – |
| 2026 | 99 | 91 | 91 | 55 | 62 | 81 | 62 | 28 | 86 | 46 | 44 |

Share of fights with an opening moneyline, in %, rounded down:

| Year | Pinnacle | DraftKings | FanDuel | BetMGM | Caesars | BetRivers | theScore | Fanatics | Hard Rock | Kalshi | Polymarket |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 2020 | – | 7 | – | 3 | 1 | – | – | – | – | – | – |
| 2021 | 100 | 11 | – | 16 | 2 | – | – | – | – | – | – |
| 2022 | 100 | 22 | 39 | 1 | 0 | 13 | – | 7 | – | – | – |
| 2023 | 100 | 42 | 16 | – | – | 29 | – | – | – | – | – |
| 2024 | 100 | 50 | 24 | 2 | 5 | 7 | 4 | – | – | – | – |
| 2025 | 99 | 28 | 23 | 10 | 8 | 23 | – | 3 | 0 | – | – |
| 2026 | 99 | 36 | 19 | 4 | 11 | 12 | 6 | 7 | 0 | – | – |

Share of fights with a closing total, in %, rounded down:

| Year | Pinnacle | DraftKings | FanDuel | BetMGM | Caesars | BetRivers | theScore | Fanatics | Hard Rock | Kalshi | Polymarket |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 2020 | – | 84 | – | 55 | 8 | – | – | – | – | – | – |
| 2021 | 100 | 44 | – | 92 | 13 | – | – | – | – | – | – |
| 2022 | 100 | 58 | 70 | 3 | – | 86 | – | – | – | – | – |
| 2023 | 100 | 69 | 85 | 2 | – | 84 | – | – | – | – | – |
| 2024 | 100 | 78 | 89 | 38 | – | 88 | 57 | – | – | – | – |
| 2025 | 100 | 93 | 96 | 38 | 73 | 86 | 2 | – | 32 | – | – |
| 2026 | 99 | 94 | 94 | 44 | 63 | 94 | 63 | – | 89 | 13 | 5 |

First fight with a closing price: Pinnacle 2021-01-16, DraftKings 2020-05-09, FanDuel 2022-01-15, BetMGM 2020-07-11, Caesars 2020-05-09, BetRivers 2022-01-15, theScore 2024-04-27, Fanatics 2022-07-09, Hard Rock 2025-03-22, Kalshi 2026-07-11, Polymarket 2026-07-11. Pinnacle starts in January 2021.

## Props

| Book | Market | Fights |
|---|---|---:|
| BetMGM | Fight goes the distance | 1,747 |
| BetMGM | How the fight ends | 883 |
| BetMGM | Method of victory | 1,674 |
| BetRivers | Fight goes the distance | 2,293 |
| BetRivers | How the fight ends | 241 |
| BetRivers | Method of victory | 1,773 |
| Caesars | Fight goes the distance | 1,733 |
| Caesars | How the fight ends | 263 |
| Caesars | Method of victory | 1,582 |
| DraftKings | Fight goes the distance | 2,555 |
| DraftKings | How the fight ends | 1,180 |
| DraftKings | Method of victory | 2,135 |
| FanDuel | Fight goes the distance | 2,309 |
| FanDuel | How the fight ends | 2,285 |
| FanDuel | Method of victory | 2,250 |
| Fanatics | Fight goes the distance | 180 |
| Fanatics | How the fight ends | 187 |
| Fanatics | Method of victory | 175 |
| Hard Rock | Fight goes the distance | 675 |
| Hard Rock | Method of victory | 289 |
| Kalshi | Fight goes the distance | 197 |
| Kalshi | How the fight ends | 77 |
| Kalshi | Method of victory | 77 |
| Pinnacle | Fight goes to decision | 464 |
| Pinnacle | Fight starts round 2 | 440 |
| Pinnacle | Fight starts round 3 | 439 |
| Pinnacle | Fight starts round 4 | 43 |
| Pinnacle | Fight starts round 5 | 43 |
| Pinnacle | Fighter 1 to win by KO/TKO | 464 |
| Pinnacle | Fighter 1 to win by decision | 463 |
| Pinnacle | Fighter 1 to win by submission | 434 |
| Pinnacle | Fighter 1 to win in round 1 | 1 |
| Pinnacle | Fighter 1 to win inside the distance | 465 |
| Pinnacle | Fighter 2 to win by KO/TKO | 465 |
| Pinnacle | Fighter 2 to win by decision | 460 |
| Pinnacle | Fighter 2 to win by submission | 407 |
| Pinnacle | Fighter 2 to win in round 3 | 1 |
| Pinnacle | Fighter 2 to win inside the distance | 466 |
| Polymarket | Fight goes the distance | 190 |
| Polymarket | Method of victory | 20 |
| theScore | Fight goes the distance | 647 |
| theScore | Method of victory | 620 |

US books: **Method of victory** (`Fighter 1 by KO/TKO`, `by KO/TKO/DQ`, `by Submission`, `by Decision`, `by KO/TKO/DQ or Submission`, `to win`, and `Draw`), **How the fight ends** (`KO/TKO`, `KO/TKO/DQ`, `Submission`, `Decision`, `Draw`) and **Fight goes the distance** (`Yes`, `No`). The selections are the ones each book published.
Pinnacle, from 2025-09-27: yes/no props on 467 fights — `Fighter N to win by KO/TKO`, `by submission`, `by decision`, `inside the distance`, `Fight goes to decision`, `Fight starts round 2` to `5`.

**How the props were checked.** Prices that cannot exist were not used: a `Draw` shorter than +1000 (19 prices: a draw is rare in the UFC), and a `Yes`/`No` pair of the same book whose margin is below 1% or above 12% (Kalshi and Polymarket: below 0% or above 6%): 81 pairs. When a book recorded a single price for a selection, it appears once, as the closing price (11,773 selections).

## Known limitations

- Pinnacle prices start in January 2021: the 2020 fights carry the US books only.
- FanDuel and BetRivers start in 2022, theScore in 2024, Hard Rock in 2025, Kalshi and Polymarket in July 2026, Fanatics in July 2022.
- The opening price of the US books exists only for the book that published the first line of the selection.
- Some US closing prices are snapshots taken hours before the fight (see the table of closing times); those more than 0.05 away from the market at the start of the fight were left out.
- 18 fights carry no price at all: 17 in 2020, when no odds were recorded for part of the cards, and 1 later (Melissa Amaya vs Tina Black, 2026-09-26: a late change of opponent, the books priced the original bout). They stay in the file so that every card is complete.

## Formats and loading

EXCEL: open the `.xlsx` files (numbers stored as numbers, text as text: no date conversion).
CODE: the CSV files, separator `;`, UTF-8 with BOM, `.` decimals.

## Licence

Single-user commercial licence: use the data, analyse it, build and sell models on it. Do not resell or redistribute the files themselves.
