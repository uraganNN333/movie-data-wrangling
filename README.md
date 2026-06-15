# Movie Data Wrangling & Analysis Project (TMDB 5000)

##  Project Overview
This project focuses on the end-to-end Data Wrangling and Exploratory Data Analysis (EDA) process using the TMDB 5000 Movies dataset. The main goal is to clean raw, messy data, handle missing values, parse complex string-formatted JSON fields (such as genres, keywords, production companies), and prepare a comprehensive, structured dataset for downstream analysis, business insights, or predictive modeling.

##  Tech Stack & Tools
* **Language:** Python 3.x
* **Data Manipulation:** Pandas, NumPy
* **Data Parsing:** `ast` (Abstract Syntax Trees), `json`
* **Visualization:** Matplotlib, Seaborn

## Repository Structure
```text
├── data/
│   ├── raw/
│   │   └── tmdb_5000_movies.csv      # Original raw dataset
│   └── processed/
│       └── movies_cleaned.csv         # Final cleaned dataset
├── notebooks/
│   └── data_wrangling.ipynb           # Step-by-step Jupyter Notebook
└── README.md                          # Project documentation
