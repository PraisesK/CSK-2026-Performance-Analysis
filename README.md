![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![Power BI](https://img.shields.io/badge/PowerBI-F2C811?style=flat&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-FF6F00?style=flat&logo=microsoft&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

# 🏏 CSK 2026 Performance Analysis

**What decided Chennai Super Kings' IPL 2026 season?** A ball-by-ball analysis of all 14 matches, built as a full pipeline from raw delivery data to an 8-page interactive Power BI report, with every finding traced back to a SQL query or a DAX measure.

**Season record: 6 wins, 8 losses (42.86% win rate). Home 4W-3L, away 2W-5L.**

-->

> **Headline finding:** CSK lost all 5 matches in which they lost 3+ powerplay wickets, and won 6 of the 7 matches in which they took 3+ wickets in the middle overs (and none of the other 7). The season was decided by early wickets on both sides of the ball.

---

## Dashboard preview

<img width="1130" height="652" alt="Batting roles dashboard" src="https://github.com/user-attachments/assets/f07ce527-dff3-4b46-9ad2-2ed1cae6708f" />
<img width="1115" height="635" alt="Match closeness dashboard" src="https://github.com/user-attachments/assets/b060ebe1-e5a4-4cd0-a76c-2a5a06ab2bb6" />
<img width="1120" height="631" alt="Samson impact and recommendations dashboard" src="https://github.com/user-attachments/assets/785b430c-9621-4fea-b66f-8c80f8202962" />
<img width="1121" height="627" alt="Bowling combination dashboard" src="https://github.com/user-attachments/assets/c6ddaa75-bc20-4796-9e8f-fa8954d41701" />



**New: Batting Positions page.** Click any CSK batter and every visual updates to show where he batted, how many runs he scored there, how fast, and which bowling types dismissed him.

<img width="1162" height="655" alt="Screenshot 2026-12-09 140649" src="https://github.com/user-attachments/assets/4ad2e4be-bd9f-4abc-a47c-866114567a02" />
<img width="1163" height="650" alt="Screenshot 2026-12-09 140928" src="https://github.com/user-attachments/assets/0f01c6f2-5ad2-42cd-9faf-fd90e5f9ffff" />
<img width="1162" height="658" alt="Screenshot 2026-12-09 141017" src="https://github.com/user-attachments/assets/c05a1f5c-0bed-4750-967f-9cdb403ae4f0" />
<img width="1162" height="657" alt="Screenshot 2026-12-09 140603" src="https://github.com/user-attachments/assets/bba1cb85-1803-469b-871f-8e7058624d51" />
<img width="1158" height="653" alt="Screenshot 2026-12-09 140741" src="https://github.com/user-attachments/assets/0853de1b-91f8-447f-9f41-0bfabc6aa3d1" />


---

## Key findings

*Every rate is shown with its match count, because the sample is small (14 matches). These are patterns in one season, not proof of cause.*

### 1. Overton + Hosein together: the biggest swing in results

| Combination status | Matches | Win rate | Wins-Losses |
|---|---|---|---|
| Both played | 6 | 83.3% | 5-1 |
| Overton only (Hosein absent) | 4 | 25.0% | 1-3 |
| Hosein only (Overton absent) | 1 | 0.0% | 0-1 |
| Neither played | 3 | 0.0% | 0-3 |

Individually: with Akeal Hosein playing, CSK won 71% (5 of 7) vs 14% (1 of 7) without him. With Jamie Overton playing, CSK won 60% (6 of 10) vs 0% (0 of 4) without him.

*Caveat: opposition, venue and toss were not controlled for, so other factors could explain part of this gap.*

### 2. Early powerplay wickets were associated with losses

| Wickets lost in powerplay | Matches | Win rate | Wins-Losses |
|---|---|---|---|
| 0-1 | 4 | 75% | 3-1 |
| 2 | 5 | 60% | 3-2 |
| 3+ | 5 | **0%** | 0-5 |

Taking wickets mattered too: with 2+ powerplay wickets taken, CSK won 80% (4 of 5), vs 22% (2 of 9) with 0-1 taken.

### 3. Sanju Samson surviving the powerplay closely tracked the result

| Samson's powerplay impact | Matches | Win rate | Avg runs | Avg SR |
|---|---|---|---|---|
| Impact | 4 | 100% (4-0) | 87.3 | 177.3 |
| Moderate | 5 | 40% (2-3) | 19.4 | 140.6 |
| Failed | 5 | 0% (0-5) | 5.8 | 119.8 |

When he survived the powerplay CSK won 4 of 4. When he was dismissed in it, CSK won 2 of 10 (20%).

*Note: Samson's dismissal is itself one of the powerplay wickets in Finding 2, so these two findings overlap and are not independent evidence.*

### 4. Middle-overs wickets were just as decisive on the bowling side

With 3+ wickets in the middle overs, CSK won 85.71% (6 of 7). With 0-2 wickets, CSK won none (0 of 7).

### 5. A decisive season, not a dramatic one

11 of 14 matches were blowouts (6 blowout losses, 5 blowout wins) against only 3 close matches (2 close losses, 1 close win). Blowout losses were driven by wicket clusters rather than slow scoring: CSK lost roughly double the powerplay and middle-overs wickets in blowout losses compared with blowout wins.

### 6. Bowling economy improved in every phase when Overton and Hosein bowled together

| Phase | Overton + Hosein | Rest of bowling |
|---|---|---|
| Powerplay | 9.03 | 10.58 |
| Middle overs | 7.78 | 9.67 |
| Death overs | 8.96 | 12.55 |

### 7. Role fit in the middle and death overs

Several batters were used in roles that did not match their output. Shivam Dube and Prashant Veer (most used at the death) had slower strike rates and needed more balls per boundary than Sarfaraz Khan and Samson in that phase, while some of the squad's most effective batters were used out of position or given too few deliveries to influence the game.

### 8. Anshul Kamboj's economy worsened through the season

8.03 in M1-M3, 10.97 in M4-M10, and 11.50 in M11-M14.

### 9. Kagiso Rabada was the most dangerous opposition bowler

6 wickets against CSK across the season, ahead of Mohammed Siraj and Eshan Malinga (4 each).

### 10. The season arc

3 straight losses to open, then 4 wins in the next 6, then 2 wins in the final 5. The heaviest defeat of the season (89 runs) came in the last match.

### 11. The top two slots were fixed, but positions 3 and 4 were a revolving door

Samson (475 runs, SR 165.5) opened in all 14 matches and Ruturaj Gaikwad (337 runs, SR 123.4) batted at 2 in all 14. Below them, the order was never settled:

| Position | Batters used (matches) | Different batters |
|---|---|---|
| 3 | Ayush Mhatre (6), Urvil Patel (6), Sarfaraz Khan (1), Matthew Short (1) | 4 |
| 4 | Kartik Sharma (5), Sarfaraz Khan (3), Shivam Dube (3), Dewald Brevis (1), Matthew Short (1), Urvil Patel (1) | 6 |

At position 3, Mhatre scored more per innings (201 runs in 6, avg 33.5, SR 177.9) while Patel scored faster (129 runs in 6, avg 21.5, SR 208). At position 4, Kartik Sharma had the most innings and runs (218 in 5 matches, SR 143), while Sarfaraz Khan scored faster in a smaller sample (67 in 3 matches, SR 176).

### 12. Several batters were moved between positions, and results varied by slot

| Batter | Matches | Runs | SR | Positions batted (matches) | Best position* |
|---|---|---|---|---|---|
| Sanju Samson | 14 | 475 | 165.5 | 1 (14) | 1 |
| Ruturaj Gaikwad | 14 | 337 | 123.4 | 2 (14) | 2 |
| Ayush Mhatre | 6 | 201 | 177.9 | 3 (6) | 3 |
| Urvil Patel | 7 | 129 | 201.6 | 3 (6), 4 (1) | 3 |
| Sarfaraz Khan | 7 | 161 | 169.5 | 3 (1), 4 (3), 5 (2), 6 (1) | 6 (1 match) |
| Kartik Sharma | 11 | 295 | 136.6 | 4 (5), 5 (3), 6 (2), 7 (1) | 4 |
| Dewald Brevis | 8 | 151 | 128.0 | 4 (1), 5 (5), 6 (2) | 4 (1 match) |
| Matthew Short | 3 | 60 | 117.7 | 3 (1), 4 (1), 5 (1) | 3 (1 match) |
| Prashant Veer | 5 | 91 | 135.8 | 6 (1), 7 (4) | 6 (1 match) |
| Shivam Dube | 12 | 270 | 158.8 | 4 (3), 6 (5), 7 (4) | 7 |
| Jamie Overton | 6 | 136 | 158.1 | 7 (2), 8 (4) | 8 |
| Anshul Kamboj | 4 | 59 | 155.3 | 8 (1), 9 (2), 11 (1) | 8 (1 match) |

*\*Best position = highest impact score (average runs per innings x strike rate / 100) at that position. See "How the Batting Positions page works". Where the best position rests on a single match, it is flagged, and should be read as indicative only.*

Notable splits:
- **Shivam Dube** scored at SR 202 at position 7 (89 runs in 4 matches) but only SR 137 at position 6 (111 runs in 5 matches).
- **Dewald Brevis** was steady at 5 (102 runs, SR 136 in 5 matches) but struggled at 6 (8 runs, SR 57 in 2 matches).
- **Kartik Sharma** was best at 4 (SR 143) and slower at 5 and 6 (SR 124 and 106).

### 13. Which bowling types dismissed CSK batters

Across the 50 dismissals with a known bowling style, right-arm fast was the most common type (17), followed by left-arm orthodox (10), right-arm fast-medium (7) and right-arm medium-fast (7). For individual batters:
- **Sanju Samson:** right-arm fast dismissed him most often (5).
- **Ruturaj Gaikwad:** right-arm fast (4) and left-arm orthodox (3).
- **Kartik Sharma:** right-arm fast (3) and left-arm orthodox (2).
- **Sarfaraz Khan:** left-arm orthodox (3).
- **Shivam Dube:** right-arm medium-fast (3).

*Dismissal counts per batter are small (mostly 1-5), so these show tendencies, not fixed weaknesses.*

---

## Recommendations (hypotheses worth testing)

1. **Protect Sanju Samson through the powerplay.** CSK won 4 of 4 when he survived it and 2 of 10 when he didn't. Worth testing whether batting-order changes can improve his survival rate.
2. **Define clear roles across the whole batting order, not just the top.** Several players suited to one position were used out of position. Positions 3 and 4 used four and six different batters across 14 matches, so settling these two slots is the clearest place to start.
3. **Use one designated finisher instead of splitting death-overs duty.** Sarfaraz Khan, Samson and Kartik Sharma hit boundaries more efficiently than Dube in that phase (small ball counts, so treat as indicative).
4. **Field Overton and Hosein together consistently.** Without both, middle-overs wicket-taking went flat and the attack became one-dimensional.
5. **Manage fitness and availability proactively.** Around 6 players missed stretches of the season, reshaping the XI repeatedly.

---

## How the Batting Positions page works

The raw data has no batting-position field, so it is derived in DAX from the ball-by-ball table.

- **Batter Positions** (calculated table): one row per batter per innings per match. Position is the order in which each batter first faced a ball in that innings. Runs and balls (excluding wides) are summed per row.
- **CSK Batters** (calculated table): a one-column lookup of CSK batters. It acts as the hub of a star schema, so one click on a batter filters the positions table and the dismissals table together without ambiguous relationship paths.
- **Strike Rate** = total runs / total balls x 100, calculated at whatever position or batter is selected.
- **Avg Runs** = total runs / matches played at that position.
- **Impact Score** = Avg Runs x Strike Rate / 100. This rewards a position only when the batter scores a lot there and scores fast, and does not depend on how many matches he played there.
- **Best Position** = the position with the highest Impact Score for the selected batter. It shows a prompt until exactly one batter is selected.
- **Visuals:** summary cards (matches, runs, strike rate, best position), runs and strike rate by position, matches batted by position, average runs against each bowling style, dismissals by bowling style, and a phase heat-map (powerplay, middle, death strike rate).

---

## Pipeline

```
Python (pandas, Google Colab)  ->  MySQL (CTEs, window functions)  ->  Power BI (Power Query + DAX)
        cleaning                      querying / analysis                  visualization
```

Raw ball-by-ball data (`ipl_2026_deliveries.csv`, cross-referenced against `matches.csv`) is filtered down to CSK's 14 matches in Python, loaded into MySQL for analysis with CTEs and window functions, then visualized in Power BI via CSV export. The Batting Positions page adds a DAX layer on top, deriving batting positions from the delivery table.

## Repository structure

```
├── README.md
├── CSK_2026_One_Page_Summary.pdf                  <- one-page findings summary
├── Dataset/                                       <- source and processed CSVs
├── Python/
│   └── ipl_2026_stage_1_data_loading.py           <- pandas cleaning + match-result pipeline
├── MYSQL/
│   ├── 02_schema_setup_and_win_rate_queries.sql   <- schema, powerplay & combination queries
│   └── 03_advanced_analysis_window_functions.sql  <- CTEs, DENSE_RANK, full batting audit
├── Power BI/
│   ├── CSK_2026_Performance_Analysis.pbix         <- 8-page report
│   └── key_measures.md                            <- DAX measures + bugs fixed, with before/after
└── Screenshots/
    └── *.png                                      <- dashboard views
```

## How to reproduce

1. Download the IPL 2026 ball-by-ball data (Kaggle) and place it in `Dataset/`.
2. Run the Python script to filter to CSK's 14 matches and build the match-result table.
3. Run the SQL scripts in order (`02_...` then `03_...`) in MySQL.
4. Export the result tables to CSV and open the `.pbix` in Power BI Desktop (refresh the CSV source paths if needed).
5. The `Batter Positions` and `CSK Batters` tables are calculated in DAX inside the `.pbix`, so they rebuild automatically on refresh. Check that the team name in the `CSK Batters` filter matches how it is written in your data.

## Data

- **Source:** ball-by-ball delivery data for all of CSK's 14 matches in the 2026 season (Kaggle), plus a `matches.csv` metadata file.
- **Verification:** all 14 match results were manually cross-checked against official Cricbuzz scorecards. Two matches had a scoring discrepancy from a double-counted `extras` column and were corrected by hand (see `Power BI/key_measures.md`).
- **Supplementary data:** the raw data has no `bowler_type` field (bowling style belongs to the player, not the delivery). A manual lookup table (bowler -> Pace/Spin) was built for all 62 distinct bowlers who dismissed a CSK batter, used to show which bowlers dismissed CSK most often (Rabada, Siraj and Malinga topped the list) and the pace/spin split for each CSK batter. The Batting Positions page uses a related bowling-style field (for example right-arm fast, left-arm orthodox) for its dismissal charts.

## Skills demonstrated

- **Python:** data cleaning and transformation with pandas
- **SQL (MySQL):** CTEs, window functions (`DENSE_RANK`, `ROW_NUMBER`), multi-step analysis
- **Power BI:** Power Query, DAX measures and calculated tables, star-schema modelling, cross-filtering, 8-page report design
- **Analytical practice:** data validation against an external source, sample-size awareness, turning findings into recommendations

## Limitations

- **Small sample.** 14 matches in total, with some splits down to n=1. Rates are shown with match counts for that reason. Several "best position" results on the Batting Positions page rest on a single match and are flagged in Finding 12.
- **Association, not causation.** Opposition strength, venue, toss and batting first vs chasing were not controlled for.
- **Overlapping findings.** Samson's powerplay dismissals are part of the powerplay wickets lost, so Findings 2 and 3 are related.
- **Batting position is inferred, not official.** It is the order in which batters first faced a ball, not the scorecard batting order. A batter who came in but never faced a ball is not counted, and an opener who started at the non-striker's end can appear one slot lower in an innings.
- **Position charts with no batter selected.** The unfiltered position charts and cards (for example "74 matches") include every team in the delivery table. Select a CSK batter for CSK-only figures.
- **Public data only.** No tracking, ball-speed, pitch or fitness data.
- **Power BI uses CSV exports,** not a live MySQL connection (the required MySQL Connector/NET version wasn't available), so pre-aggregated CSVs are loaded directly.
- **Bowler pace/spin lookup** is trimmed to a few example rows in the SQL comments (the full list covers 62 bowlers). Extend it if you fork this for another team or season.

## Next steps

- Extend to multiple IPL seasons to test whether these patterns hold.
- Compare CSK against the other nine teams to see if the powerplay, middle-overs and batting-position patterns are CSK-specific or league-wide.
- Control for batting first vs chasing, venue and opposition.
- Replace the inferred batting position with the official scorecard order.
- Build a simple win-probability model from powerplay state.

---

## Author

**Praises Kalintha** | Data Analyst (SQL, Power BI, Python)

Feedback is welcome. If you spot an error or have suggestions, please open an issue or message me.
📧 kalinthapraises777@gmail.com
🔗 [LinkedIn](https://www.linkedin.com/in/praises-kalintha-30a621354/)
💻 [GitHub](https://github.com/PraisesKalintha)

## 📄 License
This project is licensed under the MIT License.
