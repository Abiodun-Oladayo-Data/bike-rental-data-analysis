## Project Overview
This project analyzes bike rental data using Python to identify patterns in rental demand across different environmental, seasonal, and time-based factors. The analysis focuses on data inspection, preprocessing, exploratory data analysis (EDA), feature transformation, and visualization to better understand what influences bike rental activity.

The goal of the project is to demonstrate how Python can be used to clean, analyze, and visualize transportation-related data in order to generate meaningful insights that support data-driven decision-making.

---

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn

---

## Dataset
The dataset contains hourly bike rental records and related environmental variables. It includes factors that may affect rental demand, such as temperature, humidity, wind speed, visibility, seasons, holidays, and functioning day status.

Key variables in the dataset include:

- **Date** – Date of observation
- **Hour** – Hour of the day
- **Rented Bike Count** – Number of bikes rented
- **Temperature(°C)** – Temperature reading
- **Humidity(%)** – Humidity level
- **Wind speed (m/s)** – Wind speed measurement
- **Visibility (10m)** – Visibility reading
- **Seasons** – Season category
- **Holiday** – Holiday status
- **Functioning Day** – Whether the service was operating normally

---

## Project Workflow

### 1. Data Loading and Inspection
- Imported the bike rental dataset using Pandas
- Reviewed dataset structure, column names, and data types
- Checked for missing values and duplicate records

### 2. Data Preprocessing
- Performed basic cleaning and inspection of the dataset
- Standardized temperature values
- Applied Min-Max scaling to visibility values
- Evaluated appropriate data types for improved analytical efficiency

### 3. Exploratory Data Analysis (EDA)
The analysis explores bike rental demand across multiple dimensions:

- Average rented bike count by **Season**
- Rental trends by **Season and Holiday**
- Rental trends by **Season and Functioning Day**
- Hourly distribution of **Temperature** and **Rented Bike Count**
- Distribution summary of bike rentals across seasons

### 4. Feature Engineering
- Encoded categorical variables such as:
  - **Seasons**
  - **Holiday**
  - **Functioning Day**
- Saved the transformed dataset for future analysis or machine learning tasks

### 5. Data Visualization
Several visualizations were created to better understand the dataset:

- Bar chart showing **average rentals by season**
- Line plot showing **hourly bike rental trends throughout the day**
- Heatmap showing **correlation among numerical variables**
- Box plot to identify **outliers in temperature and rented bike count**

---

## Key Insights
- Bike rental demand varies significantly across different seasons.
- Rental activity changes across the day, suggesting strong time-based usage patterns.
- Environmental factors such as temperature and visibility appear to influence rental demand.
- Holidays and functioning day conditions affect how rental volumes change within seasons.

---

## Learning Outcomes
This project demonstrates practical experience in:

- Data loading and inspection with Pandas
- Data cleaning and preprocessing
- Feature scaling and normalization
- Categorical variable encoding
- Exploratory data analysis
- Data aggregation and grouping
- Data visualization with Matplotlib and Seaborn

---

## Author
Abiodun Oladayo
