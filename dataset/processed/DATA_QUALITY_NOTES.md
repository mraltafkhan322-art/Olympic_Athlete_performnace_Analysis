# Olympics Athlete Events — Power BI Ready Dataset

## Cleaning decisions
- Original uploaded file: `athlete_events_through_2026 (1).CSV`
- Original rows: 315,094
- Filter applied: retained Olympic records where `Year <= 2016`
- Rows before duplicate removal: 271,116
- Exact duplicate rows removed: 1,385
- Final rows: 269,731
- Final columns: 19

## Why filter at 2016?
In the supplied source file, records from 2018 onward have substantial missingness:
- 2018: Team/NOC missing about 21.1%; Height 3.8%; Weight 7.1%
- 2020: Team/NOC missing about 22.9%; Height 44.7%; Weight 54.5%
- 2022: Team/NOC missing about 22.9%; Height 41.5%; Weight 47.4%
- 2024: Team/NOC missing about 23.3%; Height 65.7%; Weight 70.6%
- 2026: Team/NOC missing about 24.0%; Height 63.2%; Weight 67.0%

To avoid presenting incomplete recent records as a fully comparable historical dataset, this portfolio-ready version focuses on 1896–2016, where Team and NOC are complete in this file and Height/Weight coverage is materially better. Height and Weight are still not complete, so analyses using them must state their available-record coverage.

## Missing-value handling
- `Medal` remains blank when the athlete did not win a medal. No values were fabricated.
- Added `Medal_Status`: `Won Medal` or `No Medal` for easier Power BI analysis.
- `Age`, `Height`, and `Weight` missing values are intentionally left blank.
- Added `Age_Available`, `Height_Available`, and `Weight_Available` boolean flags for completeness analysis.
- No average/median imputation was performed.

## Final missing values
ID                       0
Name                     0
Sex                      0
Age                   9315
Height               58814
Weight               61527
Team                     0
NOC                      0
Games                    0
Year                     0
Season                   0
City                     0
Sport                    0
Event                    0
Medal               229959
Medal_Status             0
Age_Available            0
Height_Available         0
Weight_Available         0

## Suggested Power BI use
- Participation by year, season, country/NOC, sport, and sex
- Medal analysis by year, NOC, sport, and event
- Age analysis with a note about missing ages
- Height/Weight analysis only on available records, alongside completeness percentages

## Important limitation
This is a cleaned and filtered copy of the uploaded CSV, not an independently verified official Olympic database. Cite the original dataset/source and its licence in the GitHub README before public distribution.
