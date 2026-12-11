# Social Media Engagement Analytics Using Python

## Project Overview

This project analyzes **5,000 social media posts** using Python to understand engagement patterns and identify factors associated with better content performance.

The analysis explores how post type, content category, country, sentiment, device type, and follower count relate to social media engagement.

## Tools & Technologies

- **Python** – Data analysis and programming
- **Pandas** – Data cleaning, manipulation, and analysis
- **NumPy** – Numerical calculations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization
- **Plotly** – Interactive visualizations
- **Jupyter Notebook** – Analysis environment

## Dataset

The dataset contains 5,000 social media records with information such as:

- User demographics: age, gender, and country
- Post information: post type and content category
- Engagement metrics: likes, comments, shares, and impressions
- Audience information: follower count and verified status
- Other attributes: device type, sentiment, hashtags, and posting date

## Project Workflow

### 1. Data Loading and Inspection
- Imported the dataset using Pandas.
- Examined dataset dimensions, column names, and data types.
- Checked data distributions and summary statistics.

### 2. Data Cleaning and Preprocessing
- Identified and handled missing values using median and mode imputation.
- Checked for duplicate records.
- Converted date columns into datetime format.
- Checked likes, comments, and shares for negative values.
- Created hashtag count and date-related features.
- Recalculated engagement rate using total interactions divided by impressions.
- Identified potential outliers and retained them for further investigation.

### 3. Exploratory Data Analysis
- Analyzed post types, content categories, countries, sentiments, and devices.
- Used GroupBy operations to compare engagement metrics.
- Examined correlations between numerical variables.
- Calculated mean, median, mode, standard deviation, variance, and percentiles.

### 4. Data Visualization
Created visualizations using Matplotlib, Seaborn, and Plotly, including:

- Bar charts and count plots
- Histograms and pie charts
- Scatter plots and box plots
- Line charts and heatmaps
- Violin plots and swarm plots
- Pair plots
- Interactive Plotly charts

## Key Business Findings

| Analysis | Key Finding |
|---|---|
| Best post type | Video – highest average engagement rate (1.1226) |
| Best content category | Food – highest average engagement rate (1.3617) |
| Top country | Brazil – highest average engagement rate (1.5369) |
| Sentiment | Negative posts had the highest average engagement rate (1.0383) |
| Device | Mobile – highest average engagement rate (1.1244) |
| Verified accounts | Higher mean engagement, but lower median engagement than non-verified accounts |
| Follower count | Almost no linear correlation with engagement rate (0.0026) |
| Watch time | Almost no linear correlation with engagement rate (-0.0010) |

## Business Recommendations

1. Explore video content because it achieved the highest average engagement.
2. Investigate food-related content strategies.
3. Study successful engagement patterns in Brazil and Australia.
4. Consider mobile users when optimizing content.
5. Investigate unusually high engagement-rate records before making business decisions.

## Project Limitations

- The dataset contains unusually high engagement-rate values. Therefore, average-based findings should be interpreted carefully.
- The dataset contains posting dates but no posting-time information, so the best time of day to publish could not be determined.
- Observed correlations and group differences do not establish causation.

## How to Run This Project

1. Clone this repository:

   ```bash
   git clone https://github.com/jenijm/Social-Media-Engagement-Analytics.git
   ```

2. Navigate to the project folder:

   ```bash
   cd Social-Media-Engagement-Analytics
   ```

3. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn plotly jupyter
   ```

4. Launch Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open `Social_Media_Engagement_Analytics.ipynb` and run the cells.

## Project Files

- `Social_Media_Engagement_Analytics.ipynb` – Complete analysis notebook
- `social_media_engagement_5000.csv` – Original dataset
- `social_media_engagement_cleaned.csv` – Cleaned dataset
- `.gitignore` – Excludes unnecessary environment and temporary files

## Conclusion

This project demonstrates practical Python data analysis skills, including data cleaning, exploratory analysis, statistical calculations, visualization, and business insight generation.

The findings provide a foundation for understanding social media engagement patterns and supporting data-driven content strategy decisions.
