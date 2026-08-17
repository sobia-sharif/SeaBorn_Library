# Data Visualization & Exploratory Data Analysis (EDA) using Seaborn

This repository demonstrates Data Visualization and Exploratory Data Analysis (EDA) using Python, Seaborn, and Matplotlib. It utilizes Seaborn's built-in **Tips** dataset to analyze feature relationships and categorical distributions.

---

## 📌 Project Features

* **Dataset Exploration:** Inspecting the full list of built-in datasets available in the Seaborn library.
* **Categorical Visualizations:** Creating a custom-styled bar plot (`sns.catplot`) showing the average total bill per day of the week.
* **Multi-Panel Pairplot Analysis:** Comparing pairwise relationships and distributions among all numerical variables simultaneously using `sns.pairplot`.
* **Custom Plot Styling:** Enhancing visuals with custom color palettes (`#bdb2ff`), edge borders, and layout tweaks.

---

## 📊 Dataset Breakdown

This project utilizes the popular **Tips Dataset**, which contains restaurant billing and tipping details:

| Column | Description | Data Type |
| :--- | :--- | :--- |
| `total_bill` | Total bill amount in dollars ($) | Numeric (Float) |
| `tip` | Tip amount given by the customer ($) | Numeric (Float) |
| `sex` | Gender of the customer (Male/Female) | Categorical |
| `smoker` | Whether there were smokers in the party | Categorical |
| `day` | Day of the week (Thur, Fri, Sat, Sun) | Categorical |
| `time` | Time of the meal (Lunch / Dinner) | Categorical |
| `size` | Total number of people at the table | Numeric (Integer) |

---

## ⚙️ Prerequisites & Installation

Ensure you have Python 3.x installed. Run the following command in your terminal to install the required libraries:

```bash
pip install seaborn matplotlib pandas
