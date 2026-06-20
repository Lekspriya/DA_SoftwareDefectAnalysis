# DA_SoftwareDefectAnalysis
A comprehensive Exploratory Data Analysis (EDA) project on software bug reports, analyzing defect patterns, severity levels, technology stacks, environments, risk factors, and monthly trends using Python and data visualization techniques.
# Software Bug Analysis and Visualization

## Overview

This project performs **Exploratory Data Analysis (EDA)** on software bug reports to identify patterns, trends, and insights related to software defects.

The analysis helps understand:

- Distribution of bugs across categories
- Severity levels of defects
- Technology-wise bug occurrences
- Developer role and environment impact
- Error code patterns
- Risk analysis
- Monthly bug trends and reporting patterns

The project uses Python and various data visualization techniques to provide meaningful insights into software quality and defect management.

---

## Dataset Features

The dataset contains information such as:

| Feature | Description |
|---------|-------------|
| Bug Id | Unique identifier for each bug |
| Bug Category | Type of bug (Performance, Memory Leak, UI, etc.) |
| Severity | Low, Medium, High, Critical |
| Tech Category | Frontend, Backend, Database, Cloud, DevOps |
| Tech Stack | Technologies involved in the bug |
| Developer Role | Role associated with the bug |
| Environment | Development, Testing, Staging, Production |
| Error Code | Error code associated with the defect |
| Risk Weight | Risk score of the bug |
| Reported Date | Date when the bug was reported |

---

## Exploratory Data Analysis (EDA)

### Univariate Analysis

- Bug Category Distribution
- Severity Distribution
- Technology Category Distribution
- Technology Stack Distribution
- Developer Role Distribution
- Environment Distribution
- Bug Domain Distribution
- Error Code Distribution

### Bivariate Analysis

- Severity vs Technology Stack
- Technology Category vs Risk Weight
- Bug Category vs Error Code
- Technology Category vs Severity
- Developer Role vs Severity
- Technology Category vs Bug Category
- Environment vs Severity
- Critical Bugs Across Categories

### Multivariate Analysis

- Monthly Bug Reporting Trend
- Monthly Severity Trend
- Monthly Bug Category Trend
- Monthly Technology Category Trend
- Top Frequently Reported Bugs
- Severity Score Distribution Across Technology Categories

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn

---


---

## Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/software-bug-analysis.git
```

Move to the project directory:

```bash
cd software-bug-analysis
```




---

## Key Insights

- Backend and Cloud technologies contribute a larger proportion of bugs.
- Critical bugs are concentrated in specific categories and environments.
- Production defects have the highest business impact.
- Error codes such as 404, 500, and 503 occur frequently, indicating recurring system issues.
- Monthly trends reveal periods of increased bug reporting, which may correspond to release cycles.

---

## Future Enhancements

- Predict bug severity using Machine Learning.
- Develop an interactive dashboard using Streamlit or Dash.
- Perform root cause analysis for recurring defects.
- Implement bug trend forecasting models.

---

## Author

**Athira A J**

Software Engineer | Python & Data Analytics Enthusiast

---

## License

This project is licensed under the MIT License.
