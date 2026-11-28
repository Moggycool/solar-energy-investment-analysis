☀️ Solar Energy Investment Analysis
===================================

### Exploratory Data Analysis and Cross-Country Solar Potential Assessment

📌 Project Overview
-------------------

This project applies data analytics and exploratory data analysis (EDA) techniques to investigate solar radiation and environmental measurement data from **Benin, Sierra Leone, and Togo**.

The project was developed as part of the **10 Academy Artificial Intelligence Mastery Program – Solar Challenge Week 0**, addressing a business challenge presented by **MoonLight Energy Solutions**.

The primary goal is to assess solar energy potential across the three countries by examining solar irradiance measurements, environmental conditions, and operational indicators. Through data profiling, data cleaning, statistical analysis, and visualization, the project seeks to identify promising locations for solar energy investments and provide evidence-based recommendations for sustainable energy development.

The analysis emphasizes three key solar radiation indicators:

*   **GHI (Global Horizontal Irradiance):** Total solar radiation received on a horizontal surface.
    
*   **DNI (Direct Normal Irradiance):** Direct solar radiation received on a surface perpendicular to the sun's rays.
    
*   **DHI (Diffuse Horizontal Irradiance):** Solar radiation received indirectly from atmospheric scattering.
    

🎯 Business Objective
---------------------

MoonLight Energy Solutions aims to improve operational efficiency, maximize renewable energy investment opportunities, and strengthen its long-term sustainability strategy.

Selecting suitable locations for solar farm development requires a systematic assessment of solar radiation patterns and environmental conditions.

This project addresses the business challenge by transforming raw environmental measurements into meaningful analytical insights that support investment prioritization and strategic decision-making.

### Key Business Questions

1.  Which country demonstrates the most favorable solar radiation characteristics?
    
2.  How do GHI, DNI, and DHI distributions differ across Benin, Sierra Leone, and Togo?
    
3.  What temporal patterns and variations can be observed in solar irradiance measurements?
    
4.  How do environmental factors such as temperature, humidity, wind speed, and precipitation relate to solar radiation?
    
5.  What data-driven considerations should guide solar installation planning and operational strategies?
    

🎯 Project Objectives
---------------------

*   Establish a structured Git and version-control workflow.
    
*   Profile and assess the quality of solar measurement datasets.
    
*   Identify and address missing values, duplicates, outliers, and data inconsistencies.
    
*   Perform exploratory data analysis for each country independently.
    
*   Investigate relationships between solar irradiance and environmental variables.
    
*   Integrate and compare cleaned datasets across the three countries.
    
*   Evaluate relative solar potential using descriptive statistics and visualizations.
    
*   Translate analytical findings into practical recommendations for renewable energy investment.
    

🌍 Geographical Scope
---------------------

The project focuses on three West African countries:

CountryAnalytical Focus🇧🇯 BeninSolar radiation characteristics and environmental conditions🇸🇱 Sierra LeoneSolar radiation characteristics and environmental conditions🇹🇬 TogoSolar radiation characteristics and environmental conditions

📊 Dataset Description
----------------------

The dataset originates from solar radiation measurement data made available through [EnergyData.info](https://energydata.info/dataset/?q=Solar+Radiation+Measurement&vocab_regions=AFR).

Each observation represents a timestamped environmental measurement containing solar irradiance, atmospheric conditions, wind characteristics, module temperatures, and operational indicators.

### Main Variables

CategoryVariablesDescriptionSolar IrradianceGHI, DNI, DHISolar radiation measurementsModule MeasurementsModA, ModBSolar radiation sensor measurementsTemperatureTamb, TModA, TModBAmbient and module temperaturesHumidityRHRelative humidityWindWS, WSgust, WSstdev, WD, WDstdevWind speed, gusts, and directionAtmospheric PressureBPBarometric pressurePrecipitationPrecipitationPrecipitation measurementsOperational IndicatorsCleaningCleaning event indicatorTimeTimestampDate and time of observations

**Dataset source:** [EnergyData.info – Solar Radiation Measurement Data](https://energydata.info/dataset/?q=Solar+Radiation+Measurement&vocab_regions=AFR)

🛠️ Technology Stack
--------------------

The project uses Python-based data analytics tools and collaborative software development practices.

Technology / ToolPurposePythonData analysis and processingPandasData manipulation and cleaningNumPyNumerical and statistical operationsMatplotlibData visualizationSeabornStatistical data visualizationJupyter NotebookInteractive analysis and documentationGitVersion controlGitHubRepository management and collaborationVS CodeDevelopment environment

🔬 Project Workflow and Tasks
-----------------------------

The project is organized into three major tasks.

### Task 1: Git and Development Environment Setup

**Objective:** Establish a consistent development environment and implement version-control practices.

Key activities:

*   Created and configured the GitHub project repository.
    
*   Initialized the local development environment.
    
*   Connected the local project to GitHub.
    
*   Practiced Git operations, including branching, committing, and pushing changes.
    
*   Established a structured workflow for collaborative development.
    

**Key deliverable:** A properly configured GitHub repository and development environment.

### Task 2: Data Profiling, Cleaning, and Exploratory Data Analysis

**Objective:** Assess the quality of each country's dataset and prepare reliable data for comparative analysis.

Each country's dataset was analyzed independently using a dedicated Git branch and Jupyter Notebook.

**Branch naming convention:**

*   eda-benin
    
*   eda-sierra-leone
    
*   eda-togo
    

**Notebook naming convention:**

*   benin\_eda.ipynb
    
*   sierra\_leone\_eda.ipynb
    
*   togo\_eda.ipynb
    

**Key analytical activities:**

1.  **Data Understanding**
    
    *   Examined dataset dimensions, columns, and data types.
        
    *   Reviewed timestamp information and measurement variables.
        
2.  **Data Quality Assessment**
    
    *   Identified missing values.
        
    *   Examined duplicate records.
        
    *   Investigated outliers and unusual observations.
        
    *   Evaluated data consistency.
        
3.  **Statistical Profiling**
    
    *   Generated descriptive statistics.
        
    *   Examined distributions and variability.
        
    *   Evaluated the characteristics of key environmental variables.
        
4.  **Data Cleaning**
    
    *   Applied appropriate data-cleaning procedures.
        
    *   Addressed identified quality issues.
        
    *   Prepared cleaned datasets for subsequent analysis.
        
5.  **Exploratory Data Analysis**
    
    *   Analyzed solar irradiance distributions.
        
    *   Investigated environmental variable relationships.
        
    *   Explored temporal patterns and trends.
        
    *   Developed visualizations to communicate analytical findings.
        

**Key deliverables:**

*   Three country-specific Jupyter Notebooks.
    
*   Cleaned datasets for Benin, Sierra Leone, and Togo.
    
*   Data quality assessment and exploratory visualizations.
    

### Task 3: Cross-Country Comparative Analysis

**Objective:** Integrate the cleaned datasets and evaluate the relative solar energy potential of Benin, Sierra Leone, and Togo.

**Working branch:** compare-countries

**Main notebook:** compare\_countries.ipynb

**Key analytical activities:**

1.  **Data Integration**
    
    *   Loaded the cleaned datasets from the three countries.
        
    *   Standardized relevant variables and data structures.
        
    *   Prepared the datasets for cross-country comparison.
        
2.  **Comparative Statistical Analysis**
    
    *   Compared GHI, DNI, and DHI distributions.
        
    *   Examined mean, median, standard deviation, and other descriptive statistics.
        
    *   Investigated differences in solar radiation characteristics.
        
3.  **Data Visualization**
    
    *   Developed comparative statistical visualizations.
        
    *   Examined irradiance distributions and variations.
        
    *   Presented country-level comparisons to support interpretation.
        
4.  **Statistical Evaluation**
    
    *   Applied appropriate statistical methods to investigate differences between countries.
        
    *   Examined the significance and practical relevance of observed patterns.
        
5.  **Investment-Oriented Interpretation**
    
    *   Evaluated the relative solar radiation characteristics of the countries.
        
    *   Identified promising investment opportunities based on the available measurements.
        
    *   Developed recommendations to support MoonLight Energy Solutions' investment strategy.
        

**Key deliverable:** An integrated comparative analysis providing an evidence-based assessment of relative solar potential.

📁 Repository Structure
-----------------------

The repository follows a structured organization to separate raw data, analytical notebooks, and project documentation.

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   solar-energy-investment-analysis/  │  ├── .github/  │  ├── data/  │   ├── benin_clean.csv  │   ├── sierra_leone_clean.csv  │   └── togo_clean.csv  │  ├── notebooks/  │   ├── benin_eda.ipynb  │   ├── sierra_leone_eda.ipynb  │   ├── togo_eda.ipynb  │   └── compare_countries.ipynb  │  ├── .gitignore  ├── README.md  └── requirements.txt   `

_Note: This is the recommended logical structure. Adjust the directory names and filenames to match the actual repository._

⚙️ Installation and Setup
-------------------------

Follow these instructions to reproduce the analysis locally.

### 1\. Clone the Repository

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   git clone https://github.com/Moggycool/solar-energy-investment-analysis.git  cd solar-energy-investment-analysis   `

### 2\. Create a Virtual Environment

**Windows:**

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   python -m venv venv  venv\Scripts\activate   `

**Linux / macOS:**

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   python3 -m venv venv  source venv/bin/activate   `

### 3\. Install Dependencies

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   pip install -r requirements.txt   `

If the requirements file is not available, install the main dependencies:

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   pip install pandas numpy matplotlib seaborn jupyter scipy   `

### 4\. Prepare the Dataset

Download the original solar measurement datasets from the [EnergyData.info source](https://energydata.info/dataset/?q=Solar+Radiation+Measurement&vocab_regions=AFR).

Place the required datasets in the appropriate project data directory and follow the paths referenced in the notebooks.

### 5\. Launch Jupyter Notebook

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   jupyter notebook   `

Open the relevant country-specific notebook or the cross-country comparison notebook to explore the analysis.

📈 Key Findings and Strategic Recommendations
---------------------------------------------

This section should communicate the most important results obtained from the analysis.

The comparative assessment should consider:

*   Relative GHI, DNI, and DHI levels.
    
*   Consistency and variability of solar radiation.
    
*   Seasonal and daily irradiance patterns.
    
*   Environmental conditions that may affect solar panel performance.
    
*   Potential operational and maintenance considerations.
    

**Investment recommendation:** Prioritize candidate locations based on measured solar resource quality, temporal consistency, environmental conditions, infrastructure feasibility, and long-term operational considerations.

_The final country ranking and investment recommendations should be populated with the actual statistical findings from the completed analysis. Solar irradiance measurements alone are not sufficient to establish the commercial viability of a solar farm._

💡 Expected Business Impact
---------------------------

The analytical outcomes are intended to support MoonLight Energy Solutions in:

*   Making evidence-based solar infrastructure investment decisions.
    
*   Identifying promising geographical areas for further site assessment.
    
*   Understanding environmental factors influencing solar energy generation.
    
*   Improving operational planning and potential maintenance strategies.
    
*   Supporting renewable energy expansion and sustainability objectives.
    

🚀 Skills Demonstrated
----------------------

This project demonstrates practical competencies in:

*   Exploratory Data Analysis (EDA)
    
*   Data Profiling and Quality Assessment
    
*   Data Cleaning and Preprocessing
    
*   Descriptive and Comparative Statistical Analysis
    
*   Data Visualization and Interpretation
    
*   Python for Data Analytics
    
*   Pandas and NumPy
    
*   Jupyter Notebook
    
*   Git and GitHub Version Control
    
*   Business Intelligence and Analytical Reporting
    
*   Data-Driven Strategic Decision-Making
    

👨‍💻 Author
------------

**Mogassa B.**

Data Analytics | Systems Analysis | Enterprise Solutions | Digital Transformation

GitHub: [@Moggycool](https://github.com/Moggycool)

📜 Acknowledgments
------------------

*   **10 Academy** – Artificial Intelligence Mastery Program and Solar Challenge Week 0.
    
*   **MoonLight Energy Solutions** – Business challenge and strategic investment scenario.
    
*   **EnergyData.info** – Source of solar radiation and environmental measurement data.
    

⭐ **If you find this project useful, feel free to explore the notebooks, review the analysis, and share your feedback.**

_Turning environmental data into actionable insights for sustainable energy investment._
