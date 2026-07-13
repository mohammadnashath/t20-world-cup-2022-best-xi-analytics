# 🏏 T20 World Cup 2022 Best XI Analytics | End-to-End Data Analytics Project

## 📖 Overview

This project demonstrates an end-to-end data analytics workflow using the **ICC Men's T20 World Cup 2022** dataset. The objective is to identify the strongest possible **Best Playing XI** based on player performance metrics and build an interactive Power BI dashboard to support data-driven team selection.

The project covers the complete analytics pipeline, from collecting raw data through web scraping to transforming, analyzing, and visualizing the data for actionable insights.

---

## 🎯 Problem Statement

How can we use data analytics to objectively select the best-performing T20 cricket team from the 2022 ICC Men's T20 World Cup?

Instead of relying on reputation or personal opinion, this project evaluates players using key batting and bowling performance metrics to assemble a balanced Best XI.

---

## 🛠 Tech Stack

- **Python**
  - Pandas
  - NumPy
- **Jupyter Notebook**
- **Power BI**
- **DAX (Data Analysis Expressions)**
- **Bright Data** (Web Scraping)
- **JSON & CSV**

---

## 📊 Project Workflow

### 1. Data Collection

- Scraped player and match statistics from **ESPN Cricinfo** using **Bright Data**.
- Exported the scraped data into multiple **JSON** files.

### 2. Data Transformation

- Loaded the JSON files into Python.
- Parsed nested JSON structures.
- Converted the raw JSON files into structured CSV datasets.

### 3. Data Cleaning

Performed data preprocessing using **Pandas**, including:

- Handling missing values
- Removing duplicates
- Standardizing column names
- Data type conversion
- Data normalization
- Dataset merging

### 4. Data Modeling

Imported the cleaned CSV files into Power BI and:

- Created relationships between tables
- Built a star schema
- Developed DAX measures
- Optimized the data model

### 5. Dashboard Development

Designed an interactive dashboard to analyze:

- Batting Performance
- Bowling Performance
- Player Comparison
- Team Composition
- Player Roles
- Performance KPIs

### 6. Best XI Selection

Selected the optimal playing XI based on statistical performance across the tournament.

---

## 📂 Project Structure

```text
T20-World-Cup-Analytics/
│
├── Data/
│   ├── Raw_JSON/
│   ├── Processed_CSV/
│
├── Notebook/
│   └── Data_Cleaning.ipynb
│
├── Dashboard/
│   └── T20_World_Cup_Analytics.pbix
│
├── Images/
│
├── README.md
│
└── requirements.txt
```

---

## 📈 Dashboard Highlights

- Interactive Player Analysis
- Dynamic KPI Cards
- Batting Statistics
- Bowling Statistics
- Role-wise Player Selection
- Team Comparison
- Performance Filters
- Best XI Recommendation

---

## 📌 Skills Demonstrated

- Web Scraping
- Data Collection
- JSON Processing
- ETL Pipeline
- Data Cleaning
- Data Transformation
- Exploratory Data Analysis (EDA)
- Data Modeling
- DAX
- Power BI Dashboard Development
- Business Intelligence
- Data Visualization

---

## 🚀 Analytics Pipeline

```
ESPN Cricinfo
        │
        ▼
Bright Data Web Scraping
        │
        ▼
Raw JSON Files
        │
        ▼
Python (Pandas)
        │
        ▼
JSON to CSV Conversion
        │
        ▼
Data Cleaning & Transformation
        │
        ▼
Clean CSV Dataset
        │
        ▼
Power BI Data Modeling
        │
        ▼
DAX Measures
        │
        ▼
Interactive Dashboard
        │
        ▼
Best Playing XI Selection
```

---

## 📷 Dashboard Preview

> Add screenshots of your Power BI dashboard here.

Example:

- Home Dashboard
- Batting Analysis
- Bowling Analysis
- Player Selection
- Best XI

---

## 🎯 Learning Outcomes

This project demonstrates practical experience in:

- Collecting real-world data through web scraping
- Working with nested JSON datasets
- Building an ETL pipeline using Python
- Cleaning and transforming data for analysis
- Developing interactive Power BI dashboards
- Creating DAX measures for business insights
- Applying data-driven decision-making techniques

---

## 📌 Data Source

- **ESPN Cricinfo**
- Data collected using **Bright Data Web Scraping**

---

## ⭐ Support

If you found this project useful, consider giving it a **⭐ Star** on GitHub.

---

## 👤 Author

**Your Name**

- GitHub: https://github.com/yourusername
- LinkedIn: https://linkedin.com/in/yourprofile
