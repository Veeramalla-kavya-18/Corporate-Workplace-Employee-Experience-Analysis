# Corporate Workplace & Employee Experience Analysis

## Project Overview

This project focuses on analyzing corporate workplace and employee experience data collected from AmbitionBox. The objective is to explore company ratings, employee reviews, workplace factors, and industry-level patterns to understand different aspects of the corporate working environment.

Using Python-based web scraping, data cleaning, exploratory data analysis (EDA), and statistical techniques, this project examines employee experience indicators such as Job Security, Work-Life Balance, and Skill Development.

The project transforms raw company information into structured datasets and meaningful analytical insights.

## Project Objectives

- Collect company information and employee experience indicators from AmbitionBox.
- Automate data collection using Python and Selenium.
- Clean and preprocess the collected dataset.
- Analyze company ratings, reviews, and industry-level patterns.
- Evaluate Job Security, Work-Life Balance, and Skill Development.
- Identify relationships between workplace experience indicators using statistical analysis.
- Summarize meaningful findings from the analysis.

## Data Source

**Platform:** AmbitionBox

Company information and employee experience details were collected from publicly accessible company listing and profile pages.

**Data Collection Summary:**
- Pages scraped: 20
- Companies collected: 400
- Final dataset: 400 rows × 13 columns

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Selenium | Automated web scraping |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical operations |
| Regular Expressions (RegEx) | Text cleaning and extraction |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| SciPy | Statistical analysis |
| Jupyter Notebook | Development and documentation |

## Dataset Description

The final cleaned dataset contains 400 company records and 13 columns.

### Company Information

- Company Name
- Overall Rating
- Reviews
- Interviews
- Jobs
- Industry
- Location

### Employee Experience Information

- Founded Year
- India Employee Count
- Global Employee Count
- Job Security
- Work-Life Balance
- Skill Development

## Project Workflow

### 1. Web Scraping

- Used Selenium to automate browser interactions.
- Collected company information from AmbitionBox listing pages.
- Extracted company profile information.
- Collected employee experience indicators from company profiles.

### 2. Data Cleaning and Preprocessing

- Handled missing and inconsistent values.
- Cleaned extracted text and numerical fields.
- Converted columns into appropriate data types.
- Prepared the final structured dataset for analysis.

### 3. Exploratory Data Analysis (EDA)

Performed analysis to understand:

- Overall company rating distribution.
- Top-rated and low-rated companies.
- Companies with the highest number of reviews.
- Industry-level comparisons.
- Employee experience indicators.
- Job Security, Work-Life Balance, and Skill Development patterns.

### 4. Statistical Analysis

Applied statistical techniques to examine relationships and differences within the dataset.

- **Correlation Analysis:** Examined relationships between employee experience indicators.
- **Spearman Correlation:** Evaluated rank-based relationships between workplace factors and overall ratings.
- **Kruskal-Wallis Test:** Examined statistical differences across groups.

## Key Findings

The analysis identified several patterns in company ratings and employee experience.

- Average overall company rating: **3.77**
- Average Work-Life Balance rating: **3.68**
- Job Security and Work-Life Balance showed positive relationships with overall ratings.
- Skill Development emerged as an important employee experience indicator.
- The Kruskal-Wallis test returned a p-value of **0.2097**.

These findings provide an overview of workplace experience patterns within the collected dataset.

## Project Structure

```text
Corporate-Workplace-Employee-Experience-Analysis/
│
├── Dataset/
│   └── AmbitionBox_Cleaned_Dataset.csv
│
├── Analysis_Results/
│   ├── low_rated_companies.csv
│   ├── top_job_companies.csv
│   ├── top_rated_companies.csv
│   ├── top_reviewed_companies.csv
│   ├── top_skill_development_companies.csv
│   ├── top_work_life_balance_companies.csv
│   ├── business_recommendations.csv
│   ├── correlation_results.csv
│   ├── employee_experience_summary.csv
│   ├── final_project_findings.csv
│   └── industry_analysis.csv
│
├── Visualizations/
│   └── Project analysis charts
│
├── Presentation/
│   └── Project presentation
│
├── Project_Video/
│   └── Project demonstration video
│
├── AmbitionBox_Web_Scraping.ipynb
│
└── README.md
```

## How to Run the Project

1. Clone or download this repository.
2. Install the required Python libraries.
3. Open Jupyter Notebook.
4. Open `AmbitionBox_Web_Scraping.ipynb`.
5. Execute the notebook cells in sequence.

### Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn selenium scipy jupyter
```

**Note:** The web scraping section requires a compatible browser and Selenium WebDriver setup. Website structure and access restrictions may change over time.

The cleaned dataset and analysis result files are also included in the repository for reference.

## Project Deliverables

- Python web scraping notebook.
- Cleaned company dataset.
- Analysis result CSV files.
- Data visualizations.
- Project presentation.
- Project demonstration video.

## Conclusion

This project demonstrates the application of Python-based web scraping, data preprocessing, exploratory data analysis, visualization, and statistical techniques to examine corporate workplace and employee experience patterns.

It provides structured insights into company ratings, industry comparisons, and important workplace factors, helping summarize the collected data through analytical findings.

---