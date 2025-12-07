📟 Emergency 911 Calls – Data Science Capstone Project

This project analyzes patterns in Emergency 911 call data using Exploratory Data Analysis (EDA), Machine Learning models, and Geospatial Clustering techniques. The goal is to identify call trends, detect high-risk zones, and understand emergency behavior across time and location.

📂 Project Structure
emergency-911-calls-capstone/
│── data/                      # dataset (not included in repo)
│── notebooks/
│   ├── 01_data_cleaning.ipynb
│   ├── 02_EDA_911_calls.ipynb
│   ├── 03_visualizations.ipynb
│   ├── 04_ML_Call_Volume_Prediction.ipynb
│   └── 05_Geospatial_Hotspot_Clustering.ipynb
│── README.md

🔍 # 1. Data Cleaning

Converted timeStamp into useful datetime features

Extracted key columns such as Reason, Hour, Day of Week, Month, Year

Handled missing values

Prepared dataset for deeper analysis

📊 2. Exploratory Data Analysis (EDA)

Key findings:

EMS calls are the most frequent emergency category

Call volume increases during working hours

Clear weekly and monthly seasonality patterns

Heatmaps show intense activity between 7 AM – 5 PM

Certain weekdays have noticeably higher emergency call volume

🎨 3. Visualizations

Includes:

Countplots for call reasons

Monthly and weekly call distribution charts

Day–Hour and Month–Day heatmaps

Yearly trends and seasonal decomposition

(📌 Plots will be added to the images/ folder)

🤖 4. Machine Learning – Predicting Daily Call Volume

Built a Random Forest Regressor to predict daily call counts.

Features used:

Year

Month

Day

DayOfWeek

WeekOfYear

Model evaluation metrics (MAE / RMSE) are shown inside the notebook.

🗺️ 5. Geospatial Hotspot Clustering

Using latitude and longitude data:

Applied K-Means Clustering

Identified 5 high-risk geographic regions

Visualized cluster centers on a scatter map

Helps emergency teams optimize ambulance placement and resource allocation

🎯 Conclusion

This project demonstrates an end-to-end Data Science workflow:

Data preprocessing

EDA + visual analytics

Machine learning modeling

Geospatial risk analysis

It is a strong portfolio-level project showcasing practical analytical and modeling skills.

🛠️ Technologies Used

Python

Pandas, NumPy

Seaborn, Matplotlib

Scikit-learn

K-Means clustering

Jupyter Notebook

👤 Author

İlayda Yüksel
Data Science & Analytics
