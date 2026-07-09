# 📊 NHANES 2020 Health Data Analysis using Python

![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-green?logo=pandas)
![NumPy](https://img.shields.io/badge/NumPy-Scientific%20Computing-blue)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-orange)
![Google Colab](https://img.shields.io/badge/Google-Colab-F9AB00?logo=googlecolab)

## 📌 Overview

This project is a **Data Analytics Capstone Project** completed during my **Corizo Virtual Internship**.

The objective of this project is to analyze the **National Health and Nutrition Examination Survey (NHANES 2020)** body measurement dataset and derive meaningful insights using statistical analysis and data visualization.

The analysis compares body measurements between **adult males and females**, computes Body Mass Index (BMI), performs Z-score normalization, and visualizes health-related trends using Python.

---

## 📂 Dataset

Dataset Source:

National Health and Nutrition Examination Survey (NHANES)

The project analyzes two datasets:

- `nhanes_adult_male_bmx_2020.csv`
- `nhanes_adult_female_bmx_2020.csv`

Total Participants:

- 👨 Male Participants: **4,081**
- 👩 Female Participants: **4,221**

Total Records Analyzed:

**8,302 Participants**

Each record contains:

- Weight (kg)
- Height (cm)
- Arm Length
- Leg Length
- Arm Circumference
- Hip Circumference
- Waist Circumference

---

# 🚀 Features

### 📥 Data Loading

- Load NHANES datasets from Google Drive
- Convert CSV files into NumPy arrays
- Extract body measurement attributes

---

### 📊 Exploratory Data Analysis (EDA)

Performed:

- Dataset inspection
- Shape analysis
- Data cleaning
- Missing value handling
- Statistical summaries

---

### 📈 Data Visualization

Created visualizations including:

- Histograms
- Box Plots
- Weight Distribution Comparison
- Male vs Female Analysis

---

### 📐 Statistical Analysis

Calculated:

- Mean
- Median
- Standard Deviation
- Variance
- Minimum
- Maximum
- Skewness
- Kurtosis

---

### 🏥 BMI Analysis

Computed Body Mass Index (BMI)

BMI Formula

BMI = Weight (kg) / Height² (m²)

Discussed:

- Advantages of BMI
- Limitations of BMI
- Health interpretation

---

### 📉 Data Normalization

Performed

- Z-score Normalization

to standardize body measurement values.

---

## 🛠 Tech Stack

- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- SciPy

---

# 📁 Project Structure

```
NHANES-Health-Data-Analysis/
│
├── Data/
│   ├── nhanes_adult_male_bmx_2020.csv
│   └── nhanes_adult_female_bmx_2020.csv
│
├── Notebook/
│   └── NHANES_Data_Analysis.ipynb
│
├── Images/
│   ├── histogram.png
│   ├── boxplot.png
│   └── bmi_analysis.png
│
├── README.md
│
└── LICENSE
```

---

# 📊 Key Analysis Performed

✔ Dataset Loading

✔ Data Cleaning

✔ Feature Selection

✔ NumPy Matrix Operations

✔ Descriptive Statistics

✔ Histogram Visualization

✔ Box Plot Analysis

✔ BMI Calculation

✔ Z-score Normalization

✔ Male vs Female Comparative Analysis

---

# 📷 Sample Visualizations

The project includes visualizations such as:

- Weight Distribution Histogram
- Male vs Female Box Plot
- BMI Analysis
- Statistical Comparisons

> Add screenshots inside the **Images/** folder and update the paths below.

```markdown
![Histogram](Images/histogram.png)

![Box Plot](Images/boxplot.png)

![BMI](Images/bmi_analysis.png)
```

---

# 📊 Key Findings

- Male participants have a higher average body weight than female participants.
- Both datasets exhibit positive skewness, indicating a small number of participants with significantly higher body weights.
- Male and female datasets show comparable variability in body measurements.
- BMI serves as a useful screening metric but has limitations when evaluating body composition.
- Z-score normalization standardizes measurements, making statistical comparisons more reliable.

---

# ▶️ Running the Project

Clone the repository

```bash
git clone https://github.com/yourusername/NHANES-Health-Data-Analysis.git
```

Move into the project folder

```bash
cd NHANES-Health-Data-Analysis
```

Install dependencies

```bash
pip install numpy pandas matplotlib scipy
```

Open

```
NHANES_Data_Analysis.ipynb
```

Run all notebook cells.

---

# 📚 Libraries Used

- NumPy
- Pandas
- Matplotlib
- SciPy

---

# 🎯 Learning Outcomes

Through this project I gained hands-on experience in:

- Exploratory Data Analysis (EDA)
- Statistical Analysis
- NumPy Matrix Operations
- Data Cleaning
- Data Visualization
- Health Data Analytics
- BMI Analysis
- Z-score Standardization
- Google Colab Workflow

---

# 📄 Internship

This project was completed as part of the

**Corizo Virtual Internship**
**Domain:** Data Analytics

---

# 👨‍💻 Author

**Gurjyot Singh**

MCA (Cloud Computing & DevOps)

GitHub: https://github.com/GurjyotSingh740-gk

LinkedIn: https://linkedin.com/in/gurjyot-singh

---

## ⭐ If you found this project useful, consider giving it a star!
