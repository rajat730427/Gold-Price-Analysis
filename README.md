# Gold Price Analysis (2016-2026)

## 📌 Project Overview
This project analyzes 10 years of gold price data (2016-2026) to understand price trends, 
volatility, and market behavior. The raw data had a lot of missing values, which were 
cleaned and structured in Excel before performing statistical analysis and visualization 
in Python, and building an interactive dashboard in Power BI.

## 🛠️ Tools Used
- **Excel** – Data cleaning (handled a large number of missing values) and preprocessing
- **Python (Pandas, NumPy, Matplotlib, Seaborn, SciPy)** – Statistical analysis and visualization
- **Power BI** – Interactive dashboard for trend and volatility visualization

## 📂 Project Files
- `gold_analysis_in_10_yrs_.ipynb` → Python notebook (statistical analysis & visualizations)
- `gold_data_set_2016-2026.csv` → Cleaned dataset (2312 records)
- `gold_data_analysis.pbix` → Power BI dashboard

## 🧹 Data Cleaning (Excel)
The original dataset had a significant number of missing values across price and volume 
fields. These were cleaned and handled in Excel before moving to analysis, resulting in a 
complete dataset of 2312 daily records with no missing values.

## 📊 Statistical Analysis (Python)
Performed descriptive statistics on gold closing prices, including:
- Mean, Median, and Mode
- Standard Deviation and Variance
- Quartiles (Q1, Q3) and Interquartile Range (IQR)

## 📈 Visualizations
- Gold price trend over 10 years
- Distribution of closing prices (histogram + KDE)
- Boxplot for outlier detection
- Price vs Moving Averages (MA20, MA50)
- 20-day volatility trend
- Daily returns distribution and trend over time

## 📉 Power BI Dashboard
Built an interactive dashboard to visualize long-term gold price trends, volatility 
patterns, and moving averages for quick market insight.

## 👤 Author
Rajat Yadav
