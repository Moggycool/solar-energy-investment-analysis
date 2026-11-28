# Solar Energy Investment Analysis: Benin, Sierra Leone, and Togo


## Project Overview

This project explores solar radiation and environmental measurement data
from **Benin, Sierra Leone, and Togo** to support data-driven solar
energy investment decisions.

The analysis was undertaken as part of the **10 Academy Solar Challenge
-- Week 0** for the business context of **MoonLight Energy Solutions**.
It focuses on understanding each country's solar resource indicators,
assessing data quality, exploring environmental conditions, and
comparing the countries to identify locations that may warrant further
investigation for solar installations.

## Business Objective

MoonLight Energy Solutions aims to identify high-potential regions for
solar installation and develop an investment strategy grounded in
reliable evidence.

This analysis supports that objective by: - Profiling and assessing the
quality of solar and environmental measurements. - Exploring the
distribution and variability of key solar radiation indicators. -
Comparing solar resource indicators across the three countries. -
Identifying patterns, relationships, and limitations that should inform
further site assessment.

> **Important:** The analysis is an initial, country-level exploration.
> Country-level results alone are not sufficient to select a specific
> installation site or establish project feasibility. Local site
> surveys, grid and demand analysis, land considerations, costs, and
> regulatory assessments are also required.

## Key Questions

1.  How do Global Horizontal Irradiance (GHI), Direct Normal Irradiance
    (DNI), and Diffuse Horizontal Irradiance (DHI) vary within each
    country?
2.  What data-quality issues, missing values, outliers, or unusual
    observations are present?
3.  How do solar radiation indicators compare across Benin, Sierra
    Leone, and Togo?
4.  What relationships exist between solar radiation and environmental
    variables such as temperature, humidity, wind, and precipitation?
5.  What evidence-based recommendations can be made for further solar
    investment assessment?

## Project Objectives

-   Set up a reproducible Python analysis environment and a Git-based
    workflow.
-   Perform country-level data profiling, cleaning, and exploratory data
    analysis (EDA).
-   Produce visualizations and descriptive statistics that explain the
    datasets.
-   Compare GHI, DNI, and DHI across the three countries.
-   Apply appropriate statistical tests to assess observed differences.
-   Communicate findings and practical recommendations while documenting
    analytical limitations.

## Geographical Scope

  Country        Analysis notebook          Git branch
  -------------- -------------------------- --------------------
  Benin          `benin_eda.ipynb`          `eda-benin`
  Sierra Leone   `sierra_leone_eda.ipynb`   `eda-sierra-leone`
  Togo           `togo_eda.ipynb`           `eda-togo`

## Dataset Description

The project dataset contains timestamped solar radiation and
environmental measurements.

  Variable           Description
  ------------------ --------------------------------------------------
  `Timestamp`        Date and time associated with a measurement
  `GHI`              Global Horizontal Irradiance
  `DNI`              Direct Normal Irradiance
  `DHI`              Diffuse Horizontal Irradiance
  `ModA`, `ModB`     Measurements from the two module/sensor channels
  `Tamb`             Ambient temperature
  `RH`               Relative humidity
  `WS`               Wind speed
  `WSgust`           Wind gust speed
  `WSstdev`          Standard deviation of wind speed
  `WD`               Wind direction
  `WDstdev`          Standard deviation of wind direction
  `BP`               Barometric pressure
  `Cleaning`         Cleaning event indicator
  `Precipitation`    Precipitation measurement
  `TModA`, `TModB`   Module temperatures

The primary solar resource indicators are **GHI, DNI, and DHI**. Other
variables provide environmental context and may help explain variation
in solar measurements.

### Data handling

-   Raw source data should be kept separate from cleaned and derived
    datasets.
-   Cleaning decisions should be documented and applied consistently.
-   Missing values, invalid measurements, and outliers should be
    investigated before they are removed or transformed.
-   The `data/` directory is excluded from version control in this
    project. Do not commit restricted, large, or otherwise unsuitable
    raw data files. Document how an authorized user can obtain the data
    and reproduce the cleaning process.

## Technology Stack

-   **Python** -- analysis and scripting
-   **Jupyter Notebook** -- interactive analysis and documentation
-   **Pandas** -- data loading, cleaning, transformation, and profiling
-   **NumPy** -- numerical operations
-   **Matplotlib / Seaborn** -- data visualization
-   **SciPy / statistical tools** -- statistical testing, where
    appropriate
-   **Git and GitHub** -- version control and collaboration

## Project Workflow

### Task 1 -- Git and Environment Setup

The project uses Git branches to organize work and make the analysis
workflow traceable.

Typical setup:

``` bash
# Clone the repository
git clone https://github.com/Moggycool/solar-energy-investment-analysis.git

# Move into the project directory
cd solar-energy-investment-analysis

# Create and activate a virtual environment (Windows)
python -m venv venv
venv\Scripts\activate

# Install project dependencies
pip install -r requirements.txt
```

If a `requirements.txt` file has not yet been created, install the
required packages:

``` bash
pip install pandas numpy matplotlib seaborn jupyter scipy
```

Launch Jupyter Notebook:

``` bash
jupyter notebook
```

### Task 2 -- Country-Level Data Profiling, Cleaning, and EDA

Each country is analyzed independently in its own Git branch and Jupyter
notebook.

  -------------------------------------------------------------------------------------------------
  Country           Branch               Notebook                   Cleaned output
  ----------------- -------------------- -------------------------- -------------------------------
  Benin             `eda-benin`          `benin_eda.ipynb`          `data/benin_clean.csv`

  Sierra Leone      `eda-sierra-leone`   `sierra_leone_eda.ipynb`   `data/sierra_leone_clean.csv`

  Togo              `eda-togo`           `togo_eda.ipynb`           `data/togo_clean.csv`
  -------------------------------------------------------------------------------------------------

The country-level workflow includes:

1.  Load the source dataset and inspect its dimensions and structure.
2.  Review column names, data types, and timestamp formatting.
3.  Calculate descriptive statistics and assess missing values.
4.  Identify invalid readings, duplicates, and potential outliers.
5.  Apply and document suitable data-cleaning procedures.
6.  Explore distributions and relationships among solar and
    environmental variables.
7.  Visualize key patterns using appropriate plots.
8.  Save cleaned data for downstream analysis, subject to the
    repository's data-handling rules.

Suggested Git workflow for each country:

``` bash
git checkout -b eda-benin
# Work on the Benin notebook and related code
git add .
git commit -m "Complete Benin data profiling and EDA"
git push -u origin eda-benin
```

Repeat with the corresponding branch names for Sierra Leone and Togo.

### Task 3 -- Cross-Country Comparison

The cross-country comparison is organized in the `compare-countries`
branch and the `compare_countries.ipynb` notebook.

The comparison focuses on:

-   GHI, DNI, and DHI distributions and descriptive statistics.
-   Differences in central tendency and variability.
-   Visual comparisons using suitable plots.
-   Relationships among solar radiation indicators.
-   Appropriate statistical tests to assess whether observed differences
    are statistically meaningful.

The interpretation should consider sample sizes, data quality,
measurement conditions, assumptions of statistical tests, and practical
significance---not only p-values.

Suggested Git workflow:

``` bash
git checkout -b compare-countries
# Work on compare_countries.ipynb
git add .
git commit -m "Add cross-country solar resource comparison"
git push -u origin compare-countries
```

## Repository Structure

The following is a suggested structure. Adjust it to match the files and
folders actually present in the repository.

``` text
solar-energy-investment-analysis/
│
├── data/
│   ├── .gitkeep
│   └── README.md
│
├── notebooks/
│   ├── benin_eda.ipynb
│   ├── sierra_leone_eda.ipynb
│   ├── togo_eda.ipynb
│   └── compare_countries.ipynb
│
├── reports/
│   └── figures/
│
├── scripts/
│
├── .gitignore
├── requirements.txt
└── README.md
```

If the notebooks are stored in the repository root rather than in
`notebooks/`, update this structure to reflect the actual layout.

## Reproducing the Analysis

1.  Clone the repository.
2.  Create and activate a Python virtual environment.
3.  Install the dependencies.
4.  Obtain the original datasets from the authorized project source.
5.  Place the source files in the expected local data location,
    following any instructions in `data/README.md`.
6.  Run the country-level notebooks.
7.  Run the cross-country comparison notebook after the cleaned datasets
    have been generated.

Example:

``` bash
git clone https://github.com/Moggycool/solar-energy-investment-analysis.git
cd solar-energy-investment-analysis

python -m venv venv
venv\Scripts\activate

pip install -r requirements.txt
jupyter notebook
```

The exact input filenames and paths should be documented in the
notebooks or in `data/README.md`. Because the data directory is excluded
from Git, a fresh clone may not contain the datasets or cleaned CSV
outputs.

## Findings and Business Recommendations

> **Complete this section with results from the executed notebooks
> before presenting the repository as a finished analytical portfolio.
> Do not insert assumed rankings or numerical results.**

Summarize the actual analysis under the following headings:

### Data Quality

-   Describe missing values, duplicates, invalid observations, and
    outliers found in each country.
-   Explain the cleaning decisions and any remaining data limitations.

### Solar Resource Comparison

-   Present the observed GHI, DNI, and DHI summary statistics for each
    country.
-   Identify meaningful differences in distributions and variability.
-   Include the most informative comparison charts from
    `compare_countries.ipynb`.

### Environmental Relationships

-   Summarize relevant relationships between solar indicators and
    environmental variables.
-   Distinguish correlation from causation.

### Recommendations

Use the evidence to identify which country or locations merit more
detailed feasibility assessment. Explain the reasoning and acknowledge
uncertainties. Recommendations should consider that a national average
can hide substantial local variation.

## Expected Business Value

The project provides an initial evidence base that can help MoonLight
Energy Solutions:

-   Compare solar resource characteristics across potential markets.
-   Understand the quality and limitations of available measurements.
-   Identify promising areas for more detailed investigation.
-   Prioritize follow-up data collection and site-level feasibility
    studies.
-   Communicate analytical findings to technical and business
    stakeholders.

## Skills Demonstrated

-   Data cleaning and preprocessing
-   Exploratory data analysis
-   Descriptive and inferential statistics
-   Data visualization and interpretation
-   Python, Pandas, and NumPy
-   Jupyter Notebook
-   Git branching and version control
-   Translating analytical findings into business recommendations

## Author

**Moggycool**

GitHub: [github.com/Moggycool](https://github.com/Moggycool)

Project repository:
[solar-energy-investment-analysis](https://github.com/Moggycool/solar-energy-investment-analysis)

## Acknowledgments

-   **10 Academy** -- Solar Challenge learning context and project
    activities.
-   **MoonLight Energy Solutions** -- business case used to frame the
    analysis.
-   The providers of the solar radiation and environmental measurement
    datasets.

------------------------------------------------------------------------

*This README documents the project scope and intended workflow. Update
the repository structure, dependency list, data instructions, charts,
findings, and recommendations to match the final contents and verified
outputs of the repository.*
