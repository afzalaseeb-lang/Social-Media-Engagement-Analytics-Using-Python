# Social-Media-Engagement-Analytics-Using-Python
A Python-based data analytics project that explores social media engagement patterns using Pandas, NumPy, Matplotlib, Seaborn, and Plotly. Includes data cleaning, exploratory data analysis, statistical analysis, data wrangling, interactive visualizations, and insights into content performance, user behaviour, device usage, and sentiment trends.

## Project Overview

This project focuses on analysing social media engagement data using Python to identify patterns, trends, and insights related to content performance, user behaviour, and audience interaction.

The analysis is performed on a dataset containing 5,000 social media records. Various Python libraries are used for data preprocessing, exploratory data analysis, statistical analysis, data manipulation, and visualization.

The primary objective is to understand how different content types, categories, audience characteristics, devices, and sentiment patterns influence social media engagement.

## Project Objectives

- Import and explore social media engagement data using Pandas and NumPy.
- Identify and handle missing values and duplicate records.
- Perform data cleaning and formatting.
- Conduct exploratory data analysis (EDA).
- Apply data wrangling techniques and create new features.
- Calculate descriptive statistical measures.
- Create visualizations using Matplotlib, Seaborn, and Plotly.
- Analyse content performance, user trends, device behaviour, and sentiment.
- Derive meaningful insights to support data-driven content strategies.

## Technologies and Libraries Used

| Technology | Purpose |
|---|---|
| Python | Programming and data analysis |
| Google Colab | Development environment |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Plotly | Interactive visualizations |

## Dataset Information

**Dataset:** `social_media_engagement_5000.csv`

**Number of records:** 5,000

The dataset contains information related to:

- User demographics
- Country and location
- Post types and content categories
- Likes, comments, and shares
- Watch time and impressions
- Follower count
- Verified account status
- Device type
- Sentiment
- Hashtags
- Engagement rate
- Post date

## Project Workflow

### 1. Data Import and Setup
- Imported the dataset using Pandas.
- Examined dataset dimensions, columns, and data types.
- Converted date and categorical columns into appropriate formats.
- Used NumPy arrays for basic numerical operations.

### 2. Data Cleaning
- Identified missing values.
- Applied median imputation to numerical columns.
- Applied mode imputation to categorical columns.
- Checked and handled duplicate records.
- Standardized categorical values and data formats.
- Examined invalid values and potential outliers.

### 3. Exploratory Data Analysis (EDA)
- Examined the first and last records.
- Analysed dataset structure and descriptive statistics.
- Identified unique values and category distributions.
- Generated correlation matrices.
- Compared average likes across post types.
- Analysed impressions across countries.

### 4. Data Wrangling
- Practised merging, concatenating, and joining DataFrames.
- Created an engagement score using likes, comments, and shares.
- Generated log-transformed engagement metrics.
- Extracted hashtag counts.
- Performed group-based analysis by post type, country, and sentiment.

### 5. Statistical Analysis
Calculated the following statistical measures:

- Mean, median, and mode
- Standard deviation and variance
- Minimum and maximum values
- Percentiles
- Skewness and kurtosis

The analysis focused on likes, comments, shares, watch time, engagement rate, and follower count.

### 6. Data Visualization

Created visualizations using Matplotlib and Seaborn, including:

**Matplotlib**
- Scatter plot – Likes vs Impressions
- Line plot – Daily Engagement Trend
- Bar chart – Posts by Content Category
- Pie chart – Gender Distribution

**Seaborn**
- Count plot – Distribution of Post Types
- Bar plot – Average Likes by Content Category
- Violin plot – Follower Count by Sentiment
- Pair plot – Relationships Between Numerical Variables

**Plotly**
- Interactive scatter plot – Likes vs Impressions, categorized by Post Type.

### 7. Final Insights and Analysis

The final analysis covered four major areas:

**Content Performance**
- Identification of post types with the highest engagement.
- Comparison of content category performance.
- Country-wise average engagement rate.

**User Trends**
- Analysis of engagement across different age groups.
- Performance comparison between verified and non-verified accounts.

**Behavioral Insights**
- Examination of the best posting time for impressions, subject to timestamp availability.
- Analysis of device type and average watch time.

**Sentiment Analysis**
- Identification of the highest-performing sentiment.
- Comparison of negative and neutral sentiment posts.

## Key Findings

- Video posts recorded the highest average engagement rate among the analysed post types.
- Food was the best-performing content category.
- Brazil recorded the highest average engagement rate among the countries analysed.
- Users aged 45–54 showed the highest average engagement rate.
- Verified accounts demonstrated higher average engagement than non-verified accounts.
- Mobile users recorded the highest average watch time.
- Negative sentiment posts achieved the highest average engagement rate.
- Posting-time analysis was limited because the dataset contained dates without specific time information.

## Repository Structure

```text
Social-Media-Engagement-Analytics/
│
├── social_media_engagement_5000.csv
│
├── Social_Media_Engagement_Analytics.ipynb
│
└── README.md
```

## How to Run the Project

1. Clone or download this repository.
2. Open Google Colab or Jupyter Notebook.
3. Upload the dataset `social_media_engagement_5000.csv`.
4. Open `Social_Media_Engagement_Analytics.ipynb`.
5. Install the required libraries if they are not already available:

```bash
pip install pandas numpy matplotlib seaborn plotly
```

6. Execute the notebook cells sequentially to reproduce the analysis and visualizations.

## Learning Outcomes

Through this project, I gained practical experience in:

- Python programming for data analytics.
- Data cleaning and preprocessing.
- Pandas DataFrame operations.
- NumPy numerical computations.
- Exploratory data analysis.
- Statistical analysis and interpretation.
- Data wrangling and feature engineering.
- Data visualization using Matplotlib and Seaborn.
- Interactive visualization using Plotly.
- Extracting meaningful business insights from datasets.

This project was completed as part of practical learning in Python and Data Analytics.

## License

This project is intended for educational and learning purposes.
