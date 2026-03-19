# 🎬 Netflix Data Analysis using Python

## 📌 Project Overview

This project focuses on analyzing Netflix movies and TV shows dataset to uncover insights about content distribution, trends, and user preferences. The analysis was performed using Python libraries such as Pandas, NumPy, and Matplotlib.

The goal of this project is to understand how Netflix content has evolved over time and identify patterns in genres, countries, and content types.

---

## 🛠️ Technologies Used

* Python 🐍
* Pandas
* NumPy
* Matplotlib

---

## 📂 Dataset Information

The dataset contains information about Netflix movies and TV shows, including:

* Title
* Type (Movie/TV Show)
* Genre
* Country
* Release Year
* Duration
* Rating
* Description

---

## 🔍 Steps Performed

### 1️⃣ Data Loading

* Loaded dataset using Pandas
* Inspected structure using `.head()`, `.info()`, `.shape`

### 2️⃣ Data Cleaning

* Handled missing values in `director`, `cast`, and `country`
* Removed rows with missing `date_added`
* Ensured data consistency

### 3️⃣ Feature Engineering

* Created new column `year_added` from `date_added`
* Processed genre data for better analysis

### 4️⃣ Exploratory Data Analysis (EDA)

* Compared Movies vs TV Shows distribution
* Identified top genres
* Analyzed content growth over time
* Studied country-wise content distribution
* Calculated average movie duration

### 5️⃣ Data Visualization

* Created bar charts to visualize:

  * Content distribution
  * Trends over time

---

## 📊 Key Insights

* Netflix has more movies than TV shows.
* Content addition increased rapidly after 2015.
* Drama and Comedy are the most popular genres.
* The average movie duration is around 90–110 minutes.
* The United States contributes the highest amount of content.

---

## 📈 Sample Visualization

(Add your charts screenshots here)

---

## 🚀 How to Run This Project

```bash
# Clone the repository
git clone https://github.com/your-username/netflix-analysis.git

# Navigate to project folder
cd netflix-analysis

# Install dependencies
pip install pandas numpy matplotlib

# Run the notebook
jupyter notebook
```

---

## 🎯 Future Improvements

* Build a recommendation system
* Add interactive dashboard (Power BI / Streamlit)
* Perform sentiment analysis on descriptions

---

## 💡 What I Learned

* Data cleaning and preprocessing
* Handling missing values
* Data analysis using Pandas
* Visualization using Matplotlib
* Extracting meaningful insights from real-world data

---

## 📬 Contact

If you have any suggestions or feedback, feel free to connect!

---

⭐ If you like this project, don’t forget to star the repository!
