# 🥊 UFC Opening & Closing Odds — Kalshi, Polymarket, Pinnacle & 8 US Books

**20 fights from 2020 to 2026**, cut from the full file: the same 177 columns, the rows copied byte for byte, and the props of the same fights.

The full dataset puts **the opening and the closing odds of 8 US sportsbooks, Pinnacle, Kalshi and Polymarket side by side, fight by fight**: DraftKings, FanDuel, BetMGM, Caesars, BetRivers, theScore, Fanatics and Hard Rock. Moneyline and total rounds, **each price with the time it was recorded**, American odds, a props table (method of victory, how the fight ends, goes the distance, Pinnacle's yes/no props) and the official results.

🥊 **[→ Get the full dataset on Whop](https://whop.com/oliviersportsdata/ufc-opening-closing-odds-kalshi-polymarket-pinnacle-8-us-books/?utm_source=github&utm_medium=dataset&utm_campaign=ufc_us&utm_content=hero)** — 3,457 fights, May 2020 to November 21, 2026 · also on [Gumroad](https://sportsdataolivier.gumroad.com/l/bovebb?utm_source=github&utm_medium=dataset&utm_campaign=ufc_us&utm_content=gumroad_hero)

Folder `sample/`: the two sample files and their README, followed by the README of the full product. `UFC_US_Verify_Before_You_Buy.ipynb`: the notebook run on the full file, results shown.

---

## One fight, every source

UFC 329 — Conor McGregor vs Max Holloway, 11 July 2026, Holloway by KO/TKO in round 1 at 1:09. Each source's closing prices:

| Source | McGregor | Holloway | Total rounds | Over | Under |
|---|---:|---:|---:|---:|---:|
| Pinnacle | +250 | -291 | 2.5 | -110 | -106 |
| DraftKings | +270 | -340 | 2.5 | -125 | -105 |
| FanDuel | +270 | -335 | 2.5 | -122 | -106 |
| Caesars | +230 | -280 | 2.5 | -131 | +100 |
| BetRivers | +260 | -335 | 2.5 | -109 | -125 |
| theScore | +240 | -290 | 2.5 | -110 | -120 |
| Fanatics | +240 | -300 | – | – | – |
| Hard Rock | +260 | -325 | 2.5 | -125 | -105 |
| Kalshi | +223 | -233 | 2.5 | +127 | -138 |
| Polymarket | +233 | -233 | 2.5 | -127 | +113 |

Kalshi and Polymarket prices are written as American odds; their implied probabilities add up to about 1.

---

## What's in this sample

| | |
|---|---|
| Fights | 20, from 2020 to 2026 |
| Prices | 1,746, each with the time it was recorded |
| Sources | 8 US books, Pinnacle, Kalshi, Polymarket |
| Files | `UFC_US_Opening_Closing_Odds_2020-2026_SAMPLE.csv` (177 columns) and `UFC_US_Props_Opening_Closing_2020-2026_SAMPLE.csv` (909 prop rows), semicolon-separated, UTF-8 with BOM |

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

---

## Who is in the full file, and from when

| Source | First closing price | Fights with a closing moneyline |
|---|---|---:|
| DraftKings | May 9, 2020 | 2,909 |
| Caesars | May 9, 2020 | 1,502 |
| BetMGM | July 11, 2020 | 1,483 |
| Pinnacle | January 16, 2021 | 3,081 |
| FanDuel | January 15, 2022 | 2,075 |
| BetRivers | January 15, 2022 | 1,986 |
| Fanatics | July 9, 2022 | 469 |
| theScore | April 27, 2024 | 586 |
| Hard Rock | March 22, 2025 | 633 |
| Kalshi | July 11, 2026 | 241 |
| Polymarket | July 11, 2026 | 229 |

Year-by-year coverage of every source, opening and closing, is in the README.

---

## Said plainly

- **Pinnacle starts in January 2021**: the 2020 fights carry the US books only. Pinnacle opens a median 12.8 days before its close and closes a median 1 minute before the fight.
- **Most US closing prices are snapshots of the market taken at the start of that part of the card**: a median 79 minutes before the fight at DraftKings, 70 at FanDuel, 833 at BetMGM. The time columns show it fight by fight.
- **The opening price of the US books is the first line published for the fight**, in the columns of the book that published it only: DraftKings has one on 1,018 fights, Pinnacle on 3,095.
- **Coverage has gaps**: BetMGM covers 14% of the 2022 fights and 2% of 2023, Caesars 4% of 2022 and none of 2023, Fanatics none in 2023 and 2024, theScore 2% in 2025.
- **Kalshi and Polymarket start on 11 July 2026**, on about 9 fights in 10 since then.
- **18 fights carry no price at all**: 17 in 2020 and one late change of opponent in 2026.
- **No Contender Series, no Road to UFC tournament nights, no cancelled bouts, no live odds.** One opening and one closing price per source and market.

---

## Verify before you buy

The notebook **[UFC US Books Odds — Verify Before You Buy](https://www.kaggle.com/code/oliviersportsdata/ufc-us-books-odds-verify-before-you-buy)** runs on the full file and recomputes the figures of the listing and of its README, each printed PASS or FAIL. It is also on [GitHub](https://github.com/ovignez-hash/ufc-opening-closing-odds-kalshi-polymarket-pinnacle-us-books/blob/main/UFC_US_Verify_Before_You_Buy.ipynb), with the results shown.

---

## Licence

Sample: free to explore and evaluate.
Full product: single commercial user. Use the data as you wish, including the models, predictions and products you sell. Redistribution and resale of the files, or of the raw data in another format, are not permitted.

**Custom samples are free for everyone: up to 25 fights, from your own list or picked at random by me.** No strings attached: it is your request and your custom file, and the sample is simply what you asked me to build for you. Just curious? Save yourself the wait: the public sample on this page is free too, and ready to download. Larger or multi-season custom extracts are paid services.

A question or a custom sample: contact@oliviersportsdata.com

---

👉 🥊 **[→ Get the full dataset on Whop](https://whop.com/oliviersportsdata/ufc-opening-closing-odds-kalshi-polymarket-pinnacle-8-us-books/?utm_source=github&utm_medium=dataset&utm_campaign=ufc_us&utm_content=bottom)** · also on [Gumroad](https://sportsdataolivier.gumroad.com/l/bovebb?utm_source=github&utm_medium=dataset&utm_campaign=ufc_us&utm_content=gumroad_bottom) 👈

---

*Olivier Sports Data — From Chicken Area 🐔*
