# IT Technology Trends Analysis — IBM Data Analyst Capstone

An end-to-end **data analytics pipeline and interactive BI dashboard** analyzing current and emerging developer technology trends using the **Stack Overflow Developer Survey**, a **Jobs API**, and **web-scraped salary benchmarks**. Data collection, wrangling, statistical EDA, and SQLite querying were built in **Python**, and interactive dashboards were delivered in **Google Looker Studio**.

---

## Dashboard Previews (Google Looker Studio)

### 1. Current Technology Usage
![Current Technology Trends](images/current_trends.png)

### 2. Future Technology Demand
![Future Technology Trends](images/future_trends.png)

### 3. Developer Demographics
![Developer Demographics](images/demographics.png)

---

## Pipeline Stages & Verified Findings

| Stage | Notebook / Artifact | Key Techniques & Verified Results |
|---|---|---|
| **1. API & Web Scraping** | `01_api_data_collection.ipynb`, `02_web_scraping.ipynb` | Queried Jobs API across skills & locations (e.g., **C: 13,498**, **Java: 2,609**, **Python: 1,173**, **Oracle: 784**, **Los Angeles: 640** postings); scraped annual salary benchmarks (**Swift: $130,801**, **Python: $114,383**, **C++: $113,865**, **JavaScript: $110,981**, **Java: $101,013**) |
| **2. Exploration & Wrangling** | `03_data_exploration.ipynb`, `04_data_wrangling.ipynb` | Audited raw survey dataset (**11,552 rows x 85 columns** across **135 countries**); removed **154 duplicates** -> **11,398 unique respondents**; imputed **32 missing `WorkLoc` values** using mode (**Office**); normalized `CompFreq` (Yearly/Monthly/Weekly) into annual compensation |
| **3. Exploratory Data Analysis** | `05_exploratory_data_analysis.ipynb` | Median annual compensation (`ConvertedComp`): **$57,745** (Women median: **$57,708**; Men respondents: **10,480**); Age mean **30.78** / median **29** (IQR **25-35**); IQR outlier analysis (Q1 **$26,868**, Q3 **$100,000**, upper fence **$209,698**) |
| **4. SQLite Querying & Viz** | `06_sqlite_data_visualization.ipynb` | Queried normalized SQLite survey tables (**11,398** master records); top current databases: **MySQL (5,469)**, **Microsoft SQL Server (4,110)**, **PostgreSQL (4,097)**, **SQLite (3,248)**, **MongoDB (3,016)** |
| **5. BI Dashboards & Story** | `images/`, `docs/Final-capstone-story.pdf` | 3-page **Google Looker Studio** report covering current vs. desired **Languages, Databases, Platforms/Environments, and Web Frameworks**, plus country, age, education, and gender demographics |

---

## Repository Structure

    IBM-capstone-project/
    |-- docs/
    |   |-- Completion-Certificate.pdf             # Official IBM / Coursera Capstone Certificate
    |   `-- Final-capstone-story.pdf               # Executive presentation deck
    |-- images/
    |   |-- current_trends.png                     # Looker Studio: Current Technology Usage
    |   |-- future_trends.png                      # Looker Studio: Future Technology Demand
    |   `-- demographics.png                       # Looker Studio: Respondent Demographics
    |-- notebooks/
    |   |-- 01_api_data_collection.ipynb           # REST API job postings collection
    |   |-- 02_web_scraping.ipynb                  # BeautifulSoup salary table scraping
    |   |-- 03_data_exploration.ipynb              # Dataset shape, schema & country coverage
    |   |-- 04_data_wrangling.ipynb                # Deduplication, imputation & salary normalization
    |   |-- 05_exploratory_data_analysis.ipynb     # Distributions, IQR outlier detection & correlation
    |   `-- 06_sqlite_data_visualization.ipynb     # SQLite querying & Matplotlib/Seaborn charts
    `-- README.md

---

## Tech Stack

* **Languages & Libraries:** Python (`pandas`, `numpy`, `requests`, `BeautifulSoup`, `matplotlib`, `seaborn`, `sqlite3`)
* **Database:** SQLite (relational survey schema queried via SQL)
* **BI & Visualization:** Google Looker Studio (3 interactive dashboard pages)
* **Verification:** [Official IBM Data Analyst Capstone Certificate](docs/Completion-Certificate.pdf)

---

## How to Explore

1. **Clone the repository**

       git clone https://github.com/Kambam-M-S/IBM-capstone-project.git
       cd IBM-capstone-project

2. **Review notebooks in sequence (`notebooks/01` -> `06`)**
   All notebooks contain saved execution outputs and can be viewed directly on GitHub or opened in JupyterLab / VS Code.

3. **Review executive presentation**
   Open `docs/Final-capstone-story.pdf` for the full analytical narrative (*note: platforms such as Linux, Docker, and AWS are categorized under Platforms/Environments in this documentation*).
