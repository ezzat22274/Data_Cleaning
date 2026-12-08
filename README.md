Data Cleaning – Ask A Manager Salary Survey 2021

📌 Project Overview

This project focuses on cleaning and preparing the Ask A Manager Salary Survey 2021 dataset using Python.

The main goal is to transform messy survey data into a cleaner, more consistent, and structured dataset suitable for further analysis.

📂 Dataset

* Dataset: Ask A Manager Salary Survey 2021
* Source: Original survey responses
* Format: CSV

🛠️ Tools & Technologies

* Python
* Pandas
* NumPy
* NLTK
* Google Colab

🔍 Data Cleaning Process

The project includes the following steps:

1. Data Inspection
    * Exploring dataset structure and dimensions.
    * Checking missing values.
    * Identifying duplicate records.
2. Column Renaming
    * Replacing long survey questions with shorter, descriptive column names.
3. Data Type Conversion
    * Converting timestamps into datetime format.
    * Converting annual salary values into numeric format.
    * Identifying categorical variables.
4. Text Cleaning
    * Removing unnecessary whitespaces.
    * Standardizing text formats.
    * Removing stopwords using NLTK.
    * Applying WordNet Lemmatization.
    * Removing special characters.
5. Category Standardization
    * Cleaning and standardizing industry names.
    * Mapping different currency descriptions into standardized currency codes.
    * Standardizing country names and responses.
6. Missing Values Handling
    * Investigating missing values.
    * Filling selected missing values.
    * Handling unspecified responses.
7. Final Dataset
    * Removing the race attribute.
    * Organizing the final columns.
    * Exporting the cleaned dataset.

📁 Repository Contents

* Cleaned Messy Data.ipynb – Complete data cleaning notebook.
* Ask A Manager Salary Survey 2021 - (Form Responses).csv – Original dataset.
* Cleaned_Survey.csv – Cleaned dataset generated after running the notebook.

▶️ How to Run

1. Open the notebook using Google Colab.
2. Make sure the original CSV dataset is accessible.
3. Install the required libraries if needed:

pip install pandas numpy nltk

4. Run all notebook cells.
5. The cleaned dataset will be exported as Cleaned_Survey.csv.

🎯 Project Objective

Demonstrate practical data cleaning skills, including data preprocessing, text normalization, missing-value handling, categorical standardization, and data preparation using Python.

⸻

Author: Mohamed Ezzat
