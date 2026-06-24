# 😴 Sleep Health & Lifestyle Analysis

A data analysis project exploring the relationship between sleep patterns, lifestyle habits, and health indicators using Python.

---

## 📁 Project Structure

```
sleep-health-analysis/
├── Sleep_Lifestyle_Health_Analysis.ipynb   # Main analysis notebook
├── Sleep_health_and_lifestyle_dataset.csv  # Dataset
└── README.md                               # Project documentation
```

---

## 📊 Dataset Overview

- **Dataset:** Sleep Health and Lifestyle Dataset
- **Source:** [Kaggle](https://www.kaggle.com/datasets/uom190346a/sleep-health-and-lifestyle-dataset)
- **Records:** 374 rows × 13 columns
- **Key Features:**
  - `Age`, `Gender`, `Occupation`
  - `Sleep Duration`, `Quality of Sleep`
  - `Stress Level`, `Heart Rate`
  - `BMI Category`, `Blood Pressure`
  - `Sleep Disorder` (Insomnia / Sleep Apnea / None)

---

## 🛠️ Libraries Used

| Library | Purpose |
|---|---|
| `NumPy` | Numerical computations |
| `Pandas` | Data loading, cleaning & manipulation |
| `Matplotlib` | Base plotting |
| `Seaborn` | Statistical visualizations |

---

## 🔍 Analysis Performed

### 🔹 Data Preprocessing
- Loaded dataset using Pandas
- Explored shape, data types, and descriptive statistics
- Handled missing values in `Sleep Disorder` column (filled with `'No Diagnosis'`)

### 🔹 Univariate Analysis
- **Age Distribution** — Histogram with KDE curve
- **Sleep Duration Distribution** — Box plot showing spread and outliers
- **Gender Distribution** — Count plot

### 🔹 Bivariate Analysis
- **BMI Category Distribution** — Count plot across BMI groups
- **Occupation Distribution** — Horizontal count plot
- **Quality of Sleep vs Sleep Disorder** — Bar plot showing disorder correlation with sleep quality
- **Heart Rate vs Age** — Bar plot and Scatter plot comparison

### 🔹 Multivariate Analysis
- **Pair Plot** — Relationships between Age, Sleep Duration, Stress Level, Heart Rate (hued by Gender)
- **Strip Plot** — Heart Rate across Occupations grouped by Sleep Disorder type

---

## 💡 Key Insights

- People with **lower quality of sleep** are more likely to be diagnosed with a sleep disorder
- **Stress levels** show a strong negative correlation with sleep duration
- Certain **occupations** (e.g., nurses, teachers) show higher heart rates and more sleep disorder cases
- **BMI category** plays a role in sleep disorder diagnosis — overweight individuals show higher disorder rates
- Age and heart rate show a mild positive relationship visible in the scatter plot

---

## ▶️ How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/sleep-health-analysis.git
   cd sleep-health-analysis
   ```

2. Open the notebook in Google Colab or Jupyter:
   ```bash
   jupyter notebook Sleep_Lifestyle_Health_Analysis.ipynb
   ```

3. Make sure required libraries are installed:
   ```bash
   pip install numpy pandas matplotlib seaborn
   ```

4. Update the dataset path in the notebook if running locally:
   ```python
   df = pd.read_csv('Sleep_health_and_lifestyle_dataset.csv')
   ```

---

## 📚 Part of

This project is part of my **SBT (Skill Based Training) — Analyzing Datasets** coursework, where I explored multiple real-world datasets using Python data analysis libraries.

Other projects in this series:
- IPL Analysis
- Mobile Phone Analysis
- AI Job Market Analysis
- Global Terrorism Analysis
- Global Security Analysis
- CarDekho Data Analysis
- Superstore Sales Analysis

---

## 👤 Author

**Vishal**  
BTech in Information Technology (IT) — Third Year  
[GitHub](https://github.com/<your-username>)
