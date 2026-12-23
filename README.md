# Olympic Athlete Performance Analysis (1896--2016)

A Power BI portfolio project exploring historical Olympic athlete
participation and medal performance from 1896 to 2016. The repository
includes a Power BI report, raw and cleaned datasets, documented DAX
calculations, data-quality notes, and presentation/report deliverables.

> **Data scope:** The analysis-ready dataset covers Olympic records from
> **1896 through 2016**. The project deliberately excludes records after
> 2016 because the supplied source file has materially higher
> missingness in several important fields for later years.

------------------------------------------------------------------------

## Table of Contents

-   [Project Overview](#project-overview)
-   [Objectives and Analysis
    Questions](#objectives-and-analysis-questions)
-   [Key Dataset Facts](#key-dataset-facts)
-   [Dashboard and Analytical
    Capabilities](#dashboard-and-analytical-capabilities)
-   [Technology Stack](#technology-stack)
-   [Repository Structure](#repository-structure)
-   [Data Sources and Files](#data-sources-and-files)
-   [Data Preparation and Quality](#data-preparation-and-quality)
-   [Data Dictionary](#data-dictionary)
-   [DAX Measures and Calculated
    Columns](#dax-measures-and-calculated-columns)
-   [Project Workflow](#project-workflow)
-   [Installation and Setup](#installation-and-setup)
-   [How to Use the Project](#how-to-use-the-project)
-   [Deliverables and Documentation](#deliverables-and-documentation)
-   [Limitations and Interpretation
    Notes](#limitations-and-interpretation-notes)
-   [Future Improvements](#future-improvements)
-   [Contributing](#contributing)
-   [License and Reuse Permissions](#license-and-reuse-permissions)
-   [Author and Contact](#author-and-contact)

------------------------------------------------------------------------

## Project Overview

The Olympic Games bring together athletes from different countries,
sports, and generations. This project uses historical athlete-event
records to explore participation patterns and medal performance across
Olympic editions.

The analysis is implemented in **Microsoft Power BI**. It uses a cleaned
dataset spanning 1896--2016 and includes DAX measures for athlete
participation, Olympic appearances, age, and medal analysis.

The repository is intended as a public-facing data analytics portfolio
project. It provides the report file and supporting materials so that
readers can inspect the analysis, review the data-preparation decisions,
and reproduce or extend the work.

## Objectives and Analysis Questions

The project is designed to help explore questions such as:

1.  How has athlete participation changed across Olympic editions?
2.  How do participation patterns vary by sport, season, country/NOC,
    and sex?
3.  How are gold, silver, and bronze medals distributed across
    countries, sports, and events?
4.  How many distinct athletes have won medals?
5.  How many Olympic editions and sports has an athlete participated in?
6.  What does the age profile of Olympic athletes look like?
7.  How should missing age, height, and weight values be considered when
    interpreting athlete characteristics?

These are analytical questions supported by the available fields and
model calculations; they should not be interpreted as claims that every
question has a dedicated visual on every report page.

## Key Dataset Facts

The repository's data-quality documentation records the following
preparation statistics:

  -----------------------------------------------------------------------
  Metric                                                   Recorded value
  ------------------------------ ----------------------------------------
  Original source rows                                            315,094

  Rows after retaining years                                      271,116
  through 2016, before duplicate 
  removal                        

  Exact duplicate rows removed                                      1,385

  Final cleaned rows                                          **269,731**

  Final cleaned columns                                            **19**

  Distinct athlete IDs                                            135,571
  represented                    

  Medal-winning athlete-event                                      39,772
  rows reported in the existing  
  project notes                  

  Official medal count reported                                    18,905
  in the existing project notes  

  Historical period analysed                                   1896--2016
  -----------------------------------------------------------------------

**Important counting distinction:** an athlete-event medal row is not
the same as an official event medal. In team events, multiple athletes
can be associated with the same awarded medal. The project's DAX
documentation therefore distinguishes an official medal calculation from
athlete-level medal participation. See [DAX
formulas](Analysis/DAX_Formulas.txt) and [data-quality
notes](dataset/processed/DATA_QUALITY_NOTES.md) for the definitions and
caveats.

## Dashboard and Analytical Capabilities

The Power BI model and documented DAX calculations support analysis
across the following themes:

### Athlete participation

-   Distinct athlete counts.
-   Sports represented per athlete.
-   Average number of sports per athlete.
-   Olympic editions represented per athlete.
-   Average number of editions per athlete.

### Medal performance

-   Official medal count, using the documented event-level
    de-duplication logic.
-   Gold, silver, and bronze medal measures.
-   Distinct medalist-athlete count.
-   Athlete-level medal entries, where relevant, distinguished from
    official event medal counts.

### Athlete demographics

-   Average age, with blank ages excluded by the standard DAX `AVERAGE`
    behavior.
-   Age categories: Under 20, 20--29, 30--39, 40+, and Unknown.
-   Age-group sort key.
-   Height and weight fields, with availability flags in the processed
    dataset.

### Analysis dimensions available in the dataset

-   Olympic year and edition (`Games`).
-   Summer/Winter season.
-   Country/team and NOC.
-   Sport and event.
-   Sex.
-   Athlete age, height, and weight, subject to missing-data
    limitations.
-   Medal category.

The exact visual layout and interactive behavior can be explored in the
[Power BI report](Analysis/Olympic_Athlete_Performance_Analysis.pbix).

## Technology Stack

The committed project files confirm the technologies below. **Exact
application build numbers were not recorded in the repository**, so this
README does not guess which specific software versions were used to
author the report.

  -----------------------------------------------------------------------
  Technology              Role in this project    Version information
  ----------------------- ----------------------- -----------------------
  Microsoft Power BI      Open and interact with  Version/build not
  Desktop                 the `.pbix` report;     recorded. Use a current
                          inspect visuals and     Power BI Desktop
                          model                   release compatible with
                                                  the report.

  Power Query             Data import and         Power BI
                          preparation steps       Desktop-integrated;
                          referenced by the       exact engine version
                          project model           not recorded.
                          documentation           

  Data Analysis           Measures and calculated DAX engine version is
  Expressions (DAX)       columns for athlete,    tied to the Power BI
                          age, and medal analysis Desktop build; exact
                                                  build not recorded.

  CSV                     Storage format for raw  Text format; no
                          and processed tabular   separate software
                          data                    version applies.

  Git and GitHub          Source control and      Git version not pinned;
                          project hosting         any recent Git
                                                  installation is
                                                  suitable.

  Microsoft PowerPoint    View the supplied       Version used to create
                          presentation            the presentation is not
                          deliverable             recorded.
  -----------------------------------------------------------------------

No Python, SQL database, or separate package installation is required by
the committed workflow described in this repository.

## Repository Structure

``` text
Olympic_Athlete_performnace_Analysis/
│
├── Analysis/
│   ├── DAX_Formulas.txt
│   └── Olympic_Athlete_Performance_Analysis.pbix
│
├── dataset/
│   ├── raw_data/
│   │   └── athlete_events.csv
│   │
│   └── processed/
│       ├── DATA_QUALITY_NOTES.md
│       └── olympics_athlete_events_clean_1896_2016.csv
│
├── report/
│   └── olympic data pdf.pdf
│
├── result/
│   ├── Olympic_Athlete_Performance_Analysis_1896-2016.pptx
│   └── Olympic_Project_Report.pdf
│
└── README.md
```

The tree above reflects the files currently present in the GitHub
repository. There is currently **no dedicated screenshots/images
folder** in the committed project.

## Data Sources and Files

### Raw dataset

-   [Open raw athlete-event CSV](dataset/raw_data/athlete_events.csv)
-   Repository path: `dataset/raw_data/athlete_events.csv`
-   This is the source CSV retained in the project repository.

### Processed dataset

-   [Open cleaned 1896--2016
    CSV](dataset/processed/olympics_athlete_events_clean_1896_2016.csv)
-   Repository path:
    `dataset/processed/olympics_athlete_events_clean_1896_2016.csv`
-   This is the 19-column analysis-ready dataset used for the historical
    analysis.

### Data-quality documentation

-   [Read data-quality notes](dataset/processed/DATA_QUALITY_NOTES.md)
-   Documents the year filter, duplicate removal, missing-value
    handling, and known limitations.

### Analysis files

-   [Open Power BI
    report](Analysis/Olympic_Athlete_Performance_Analysis.pbix)
-   [Review DAX formulas](Analysis/DAX_Formulas.txt)

### Reports and presentation

-   [Open project PDF report](result/Olympic_Project_Report.pdf)
-   [Open historical analysis
    presentation](result/Olympic_Athlete_Performance_Analysis_1896-2016.pptx)
-   [Open the PDF in the report folder](report/olympic%20data%20pdf.pdf)

The two PDF paths are both present in the repository and currently refer
to the same Git blob content.

> **Dataset attribution:** the repository contains the raw CSV but does
> not currently document a verified original publisher/source URL or the
> source dataset's reuse licence. Confirm and add the original source
> attribution and its licence terms before redistributing the data or
> treating it as cleared for reuse.

## Data Preparation and Quality

The committed [data-quality
notes](dataset/processed/DATA_QUALITY_NOTES.md) describe the preparation
process.

### Preparation steps

1.  Start with the supplied athlete-event CSV, recorded as containing
    315,094 rows.
2.  Retain Olympic records with `Year <= 2016`.
3.  The filtered dataset contained 271,116 rows before duplicate
    removal.
4.  Remove 1,385 exact duplicate rows.
5.  Retain 269,731 rows and 19 columns in the processed dataset.
6.  Preserve missing values in age, height, weight, and medal fields
    rather than fabricating values.
7.  Add helper fields for medal status and demographic-field
    availability.

### Why the analysis ends in 2016

The project's quality review identified substantially higher missingness
in several fields for records from 2018 onward, particularly team/NOC,
height, and weight. The processed portfolio dataset therefore focuses on
1896--2016 to avoid presenting the later, less complete records as
directly comparable historical observations.

### Missing-value handling

-   `Medal` remains blank for athletes without a medal; blank values are
    not replaced with an invented medal category.
-   `Medal_Status` distinguishes `Won Medal` from `No Medal`.
-   Missing `Age`, `Height`, and `Weight` values remain blank.
-   `Age_Available`, `Height_Available`, and `Weight_Available` indicate
    whether the corresponding value is present.
-   No mean or median imputation is documented.

### Missing values in the processed dataset

  Column                       Missing values
  -------------------------- ----------------
  Age                                   9,315
  Height                               58,814
  Weight                               61,527
  Medal                               229,959
  Other documented columns                  0

For height- or weight-based comparisons, interpret results alongside the
number or percentage of records with available values. Missingness may
affect the representativeness of those comparisons.

## Data Dictionary

The processed dataset contains 19 fields, as documented by the project's
quality notes.

  -----------------------------------------------------------------------
  Field                               Description
  ----------------------------------- -----------------------------------
  `ID`                                Athlete identifier used to
                                      distinguish athletes in the source
                                      data.

  `Name`                              Athlete name.

  `Sex`                               Athlete sex value as recorded in
                                      the source dataset.

  `Age`                               Athlete age; may be blank.

  `Height`                            Athlete height; may be blank.

  `Weight`                            Athlete weight; may be blank.

  `Team`                              Team name associated with the
                                      athlete-event record.

  `NOC`                               National Olympic Committee code.

  `Games`                             Olympic edition label.

  `Year`                              Year of the Olympic edition.

  `Season`                            Olympic season, such as Summer or
                                      Winter.

  `City`                              Host city recorded for the edition.

  `Sport`                             Sport category.

  `Event`                             Event in which the athlete
                                      participated.

  `Medal`                             Medal category; blank when no medal
                                      was recorded.

  `Medal_Status`                      Derived status: `Won Medal` or
                                      `No Medal`.

  `Age_Available`                     Availability flag for `Age`.

  `Height_Available`                  Availability flag for `Height`.

  `Weight_Available`                  Availability flag for `Weight`.
  -----------------------------------------------------------------------

## DAX Measures and Calculated Columns

The repository includes [DAX_Formulas.txt](Analysis/DAX_Formulas.txt),
which documents model calculations.

### Existing measures documented in the formula file

-   `Sports per Athlete`
-   `Average Sports per Athlete`
-   `Editions per Athlete`
-   `Average Editions per Athlete`
-   `Official Medals`
-   `Official Gold`
-   `Official Silver`
-   `Official Bronze`
-   `Average Age`
-   `Medalist Athletes`
-   `avg_age` in the `Athlete_data` table

### Existing calculated columns documented

-   `Age_Group`
-   `Age_group_sort`

### Medal-counting logic

The documented `Official Medals` measure de-duplicates medal awards
using the combination of Olympic edition (`Games`), NOC, event, and
medal category. This is intended to avoid counting every member of a
medal-winning team as a separate official event medal.

An athlete-level medal tally answers a different question: it counts
medal entries associated with athletes, so team-event roster members can
each contribute an athlete medal entry.

### Formula documentation caveat

The DAX file states that its formulas were extracted from a companion
Power BI template and may not perfectly match a PBIX edited later. It
also separates existing model calculations from optional suggested
measures. Compare the formula list with the current PBIX model before
treating it as a complete export of the report's calculations.

## Project Workflow

The following diagram summarizes the documented data and analysis
workflow.

``` mermaid
flowchart TD
    A["Raw athlete-event CSV"] --> B["Inspect source data"]
    B --> C["Filter Olympic records: Year <= 2016"]
    C --> D["Remove exact duplicate rows"]
    D --> E["Preserve missing values and add availability/status fields"]
    E --> F["Processed 1896–2016 CSV"]
    F --> G["Power BI data model"]
    G --> H["DAX measures and calculated columns"]
    H --> I["Interactive Olympic performance report"]
    I --> J["PDF report and presentation deliverables"]

    K["Data-quality notes"] -.-> B
    L["DAX formula documentation"] -.-> H
```

### Analytical model concept

``` mermaid
flowchart LR
    subgraph DATA["Data inputs"]
        A["Athlete-event records"]
        B["Year and Games"]
        C["Sport and Event"]
        D["Team and NOC"]
        E["Age, Height, Weight"]
        F["Medal and Medal Status"]
    end

    A --> G["Power BI model"]
    B --> G
    C --> G
    D --> G
    E --> G
    F --> G

    G --> H["Participation analysis"]
    G --> I["Medal analysis"]
    G --> J["Athlete profile analysis"]

    H --> K["Report visuals and interactive exploration"]
    I --> K
    J --> K
```

These are conceptual diagrams of the documented project workflow and
available analysis dimensions; they are not a claim that the repository
contains a separately exported physical database schema.

## Installation and Setup

### 1. Prerequisites

Install or have access to:

-   **Windows** with a compatible version of [Microsoft Power BI
    Desktop](https://powerbi.microsoft.com/desktop/).
-   [Git](https://git-scm.com/downloads), if you want to clone the
    repository using the command line.
-   A PDF reader to view the report.
-   Microsoft PowerPoint or a compatible presentation viewer to open the
    `.pptx` deliverable.

Power BI Desktop is the primary application required to open and
interact with the report. The exact Power BI Desktop build used to
author the file is not recorded in the repository; if the report prompts
for an update or compatibility action, use a current supported release
and retain a copy of the original file.

### 2. Clone the repository

Open a terminal or Git Bash and run:

``` bash
git clone https://github.com/mraltafkhan322-art/Olympic_Athlete_performnace_Analysis.git
cd Olympic_Athlete_performnace_Analysis
```

Alternatively, open the [GitHub
repository](https://github.com/mraltafkhan322-art/Olympic_Athlete_performnace_Analysis)
and use **Code → Download ZIP**, then extract the archive.

### 3. Confirm the project files

Check that the downloaded project contains:

-   `Analysis/Olympic_Athlete_Performance_Analysis.pbix`
-   `dataset/raw_data/athlete_events.csv`
-   `dataset/processed/olympics_athlete_events_clean_1896_2016.csv`
-   `dataset/processed/DATA_QUALITY_NOTES.md`
-   `Analysis/DAX_Formulas.txt`

### 4. Open the Power BI report

1.  Launch Power BI Desktop.
2.  Select **File → Open report**.
3.  Browse to `Analysis/Olympic_Athlete_Performance_Analysis.pbix`.
4.  Wait for the report and model to load.
5.  If Power BI displays a data-source or privacy prompt, review it and
    select the appropriate local-file settings for your environment.
6.  If a source path cannot be found, use **Transform data → Data source
    settings** (or the relevant Power Query source step) to point the
    query to the matching CSV in the cloned repository.
7.  Apply the changes and refresh the report if required.

**Data-source note:** the repository includes both raw and processed CSV
files. The processed file is the documented 1896--2016 analysis-ready
dataset. The exact source-path configuration embedded in the PBIX has
not been independently documented here, so verify the query source in
Power BI before refreshing.

### 5. Review the calculations

Open `Analysis/DAX_Formulas.txt` in a text editor to review the
documented measures and calculated columns. Treat optional suggested
measures as examples, not as calculations guaranteed to exist in the
current PBIX.

### 6. Review the supporting outputs

-   Open `result/Olympic_Project_Report.pdf` in a PDF reader.
-   Open `result/Olympic_Athlete_Performance_Analysis_1896-2016.pptx` in
    PowerPoint or a compatible presentation viewer.
-   Review `dataset/processed/DATA_QUALITY_NOTES.md` before interpreting
    the dataset.

## How to Use the Project

1.  Open the PBIX report in Power BI Desktop.
2.  Explore the report pages and visuals.
3.  Use available report filters and slicers to examine Olympic year,
    season, country/NOC, sport, event, sex, and medal category where
    those fields are exposed in the report.
4.  Compare official medal measures with athlete-level medal
    participation carefully.
5.  Review missing-value counts before interpreting age, height, or
    weight analyses.
6.  Use the DAX formula file to understand or extend the documented
    calculations.
7.  Use the cleaned CSV as the starting point for independent analysis,
    while respecting the dataset's source attribution and licence
    requirements.

## Deliverables and Documentation

  ---------------------------------------------------------------------------------------------------------------
  Deliverable                                                                 Description
  --------------------------------------------------------------------------- -----------------------------------
  [Power BI report                                                            Main interactive analysis file.
  (`.pbix`)](Analysis/Olympic_Athlete_Performance_Analysis.pbix)              

  [DAX formulas](Analysis/DAX_Formulas.txt)                                   Documented measures and calculated
                                                                              columns, including counting notes.

  [Raw dataset](dataset/raw_data/athlete_events.csv)                          Source CSV stored in the
                                                                              repository.

  [Processed                                                                  Cleaned 1896--2016 dataset for
  dataset](dataset/processed/olympics_athlete_events_clean_1896_2016.csv)     analysis.

  [Data-quality notes](dataset/processed/DATA_QUALITY_NOTES.md)               Preparation decisions, missingness,
                                                                              and limitations.

  [PDF project report](result/Olympic_Project_Report.pdf)                     PDF report deliverable.

  [PowerPoint                                                                 Presentation deliverable.
  presentation](result/Olympic_Athlete_Performance_Analysis_1896-2016.pptx)   
  ---------------------------------------------------------------------------------------------------------------

**Screenshots:** no standalone dashboard screenshots are currently
committed to the repository. The PDF report and PowerPoint presentation
are linked above as available visual documentation. Add screenshots to a
dedicated folder (for example, `assets/screenshots/`) and update this
section if you later publish them.

## Limitations and Interpretation Notes

-   **Historical coverage:** the processed analysis dataset ends
    in 2016. It should not be described as a complete dataset of all
    Olympic editions through the present.
-   **Source provenance:** the repository does not currently identify a
    verified original publisher URL or licence for the source CSV.
    Confirm these details before redistribution.
-   **Missing demographics:** age, height, and weight contain missing
    values. Height- and weight-based conclusions may be affected by
    incomplete coverage.
-   **Medal definitions:** athlete medal entries and official event
    medal counts are different metrics, especially for team events.
-   **DAX documentation:** the formula file may reflect a companion
    template rather than every change in the current PBIX.
-   **No independent official-data validation:** the processed file is
    documented as a cleaned and filtered copy of the supplied CSV, not
    as an independently verified official Olympic database.
-   **Report screenshots:** separate screenshot assets are not currently
    included in the repository.

## Future Improvements

Potential next steps for the project include:

-   Add screenshots of each report page to an `assets/screenshots/`
    directory.
-   Record the exact Power BI Desktop version used to author and test
    the PBIX.
-   Document the original dataset publisher, source URL, and licence.
-   Add a reproducible data-preparation script or step-by-step Power
    Query documentation.
-   Add a model/schema diagram based on the actual Power BI
    relationships.
-   Add a metric glossary describing the definitions and intended
    interpretation of each KPI.
-   Validate medal totals against a clearly cited official reference and
    document any differences.
-   Add a release/version history and a short changelog.

## Contributing

Suggestions, issue reports, and improvements are welcome.

1.  Fork the repository.

2.  Create a feature branch:

    ``` bash
    git checkout -b feature/your-improvement
    ```

3.  Make your changes and document any data-preparation or
    metric-definition updates.

4.  Check that links and diagrams render correctly in GitHub.

5.  Commit and push your changes.

6.  Open a pull request describing the change and its purpose.

For changes to medal calculations or data-cleaning rules, include the
rationale and explain how the change affects previously reported
figures.

## License and Reuse Permissions

**No open-source licence is currently specified for this repository.**

Until the repository owner adds a licence, reuse permissions for the
project code, report, documentation, and other original materials are
**not yet defined**. Do not assume that the materials may be copied,
modified, redistributed, or used commercially.

The source dataset may have separate terms set by its original
publisher. Those terms must be identified and followed independently
before redistributing the dataset.

If you want to permit reuse, add an appropriate `LICENSE` file after
deciding which licence applies to the project and confirming that the
underlying dataset and other included assets can be distributed under
those terms.

## Author and Contact

**Altaf Khan**

-   GitHub: [@mraltafkhan322-art](https://github.com/mraltafkhan322-art)
-   Project repository:
    [Olympic_Athlete_performnace_Analysis](https://github.com/mraltafkhan322-art/Olympic_Athlete_performnace_Analysis)

------------------------------------------------------------------------

*Built as a data analytics portfolio project to explore historical
Olympic athlete participation and performance using Power BI.*



