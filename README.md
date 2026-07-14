<div align="center">

# 🏥 Healthcare Inpatient Discharge Analysis

### End-to-End Exploratory Data Analysis using the SPARCS 2024 Dataset

![Python](https://img.shields.io/badge/Python-3.11-blue?style=for-the-badge&logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas)
![EDA](https://img.shields.io/badge/EDA-Business%20Analytics-success?style=for-the-badge)
![Healthcare](https://img.shields.io/badge/Domain-Healthcare-red?style=for-the-badge)

</div>

---

# 🧠 About the Project

This project presents an end-to-end Exploratory Data Analysis (EDA) on the **SPARCS 2024 Hospital Inpatient Discharge** dataset containing **2.1+ million inpatient records** across New York State.

The objective is to transform raw healthcare data into actionable business insights through data cleaning, preprocessing, aggregation, visualization, and storytelling.

The notebook answers real-world business questions that hospital administrators and healthcare decision-makers may face regarding patient demand, hospital utilization, disease burden, insurance utilization, healthcare costs, and operational efficiency.

---

# 📊 Dataset Snapshot

| Property | Value |
|----------|-------|
| Dataset | SPARCS 2024 Hospital Inpatient Discharges |
| Records | 2,196,737+ |
| Features | 33 |
| Domain | Healthcare Analytics |
| Tool | Python |
| Notebook | Jupyter / Google Colab |

---

# 🔄 Analytics Workflow

```mermaid
graph LR
A[Load Dataset] --> B[Initial Exploration]
B --> C[Data Quality Assessment]
C --> D[Data Cleaning]
D --> E[Missing Value Treatment]
E --> F[EDA]
F --> G[Business Questions]
G --> H[Visualizations]
H --> I[Business Insights]
I --> J[Recommendations]
```

---

# 🧹 Data Cleaning & Preprocessing

- Converted mixed datatype columns into numerical format.
- Cleaned **Birth Weight** and **Length of Stay**.
- Imputed missing values using statistical techniques.
- Removed records missing critical hospital identifiers.
- Standardized insurance and procedure information.
- Validated final dataset before analysis.

---

# ❓ Business Questions Answered

1. Which hospitals handle the highest inpatient volume?
2. Which patient demographics contribute the most admissions?
3. What are the most common diagnoses?
4. Which diseases produce the longest hospital stays?
5. Which hospitals have the highest average Length of Stay?
6. Does Severity of Illness increase Length of Stay?
7. Which admission types consume the most resources?
8. Which counties generate the highest demand?
9. How does insurance type affect healthcare utilization?
10. Which hospitals treat the highest-risk patients?
11. What are the most common discharge outcomes?
12. Which factors influence Length of Stay the most?

---

# 📈 Major Visualizations

- Pareto Chart
- Population Pyramids
- Treemap
- Box Plot
- Horizontal Bar Charts
- Scatter Plot
- Bubble Chart
- Comparative Tables

---

# 💡 Key Findings

- Hospital admissions are concentrated among a small number of facilities.
- Elderly patients contribute the highest admission volume.
- Liveborn deliveries, Septicemia and Heart Failure are among the most frequent diagnoses.
- Severity of illness strongly influences Length of Stay.
- Trauma and Emergency admissions consume the greatest healthcare resources.
- Medicare accounts for a substantial proportion of inpatient utilization.
- High-risk hospitals generally manage more complex patient populations.

---

# 🛠️ Tech Stack

| Category | Tools |
|----------|------|
| Programming | Python |
| Data Analysis | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn, Plotly |
| Environment | Google Colab, Jupyter Notebook |
| Version Control | Git & GitHub |

---

# 📂 Repository Structure

```
├── Healthcare_EDA.ipynb
├── README.md
├── dataset/
└── images/
```

---

# 🚀 Getting Started

```bash
git clone <your-repository-url>

pip install pandas numpy matplotlib seaborn plotly

jupyter notebook
```

Run all notebook cells sequentially.

---

# 🎯 Business Recommendations

- Increase resources for high-volume hospitals.
- Improve emergency care preparedness.
- Expand geriatric healthcare services.
- Use predictive analytics for bed management.
- Strengthen preventive healthcare programs.
- Allocate funding based on regional healthcare demand.

---

# 🔮 Future Scope

- Predict Length of Stay using Machine Learning.
- Forecast hospital resource utilization.
- Readmission prediction.
- Mortality risk prediction.
- Interactive Power BI/Tableau dashboard.

---

# ⭐ If you found this project useful

Please consider giving the repository a ⭐ on GitHub.

---

<div align="center">

### Made with ❤️ by Yash and Nikhil Kumar

*Turning healthcare data into actionable insights through analytics.*

</div>
