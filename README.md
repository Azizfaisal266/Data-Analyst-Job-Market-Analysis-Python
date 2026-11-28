# Data Analyst Job Market Analysis – Python

## Introduction

This project explores the job market for **Data Analyst and Senior Data Analyst roles in the United States** using Python.

The analysis focuses on understanding salary trends, identifying the most in-demand skills, exploring the highest-paying skills, and investigating the relationship between the number of skills required and median salaries.

## Objectives

- Analyze salary distributions for Data Analyst and Senior Data Analyst roles.
- Identify the most in-demand skills in the US job market.
- Explore the highest-paying skills for both roles.
- Compare skill demand and salary differences between the two positions.
- Investigate whether jobs requiring more skills offer higher salaries.

## Tools & Technologies

- **Python** – Programming language.
- **Pandas** – Data manipulation and analysis.
- **NumPy** – Numerical computing.
- **Matplotlib** – Data visualization.
- **Seaborn** – Statistical data visualization.
-  **Google Colab** – Interactive analysis.

## Repository Structure

```text

Data-Analyst-Job-Market-Analysis-Python/
│
├── notebooks/
│   ├── EDA.ipynb
│   ├── Job_Demand.ipynb
│   │
│   └── images/
│       ├── Skillpercent/
│       │   └── Skillpercent.png
│       │
│       ├── SkillsvsSalaryforDA/
│       │   └── SkillsvsSalaryforDA.png
│       │
│       ├── SkillsvsSalaryforSDA/
│       │   └── SkillsvsSalaryforSDA.png
│       │
│       ├── TopskillsforDA/
│       │   └── TopskillsforDA.png
│       │
│       ├── TopskillsforSDA/
│       │   └── TopskillsforSDA.png
│       │
│       ├── Disof_MedSalaryDA/
│       │   └── Disof_MedSalaryDA.png
│       │
│       └── Disof_MedSalarySDA/
│           └── Disof_MedSalarySDA.png
│
├── README.md
│
└── requirements.txt

```

## Analysis & Visualizations

### 1. Exploratory Data Analysis (EDA)

Explore the dataset, understand its structure, examine missing values, and investigate salary distributions.

**Notebook:** [EDA.ipynb](notebooks/EDA.ipynb)

### 2. Skills Demand Analysis

Identify and compare the most in-demand skills for Data Analyst and Senior Data Analyst positions.

**Visualizations:**
- Skill demand percentages.
- ![Skill Percentage](notebooks/images/Skillpercent.png)

### 3. Skills vs. Salary Analysis

Investigate the relationship between the number of required skills and median yearly salaries.

**Visualizations:**
- Skills vs. Salary for Data Analysts.
- ![SkillvsSalary](notebooks/images/SkillsvsSalaryforDA.png)
- Skills vs. Salary for Senior Data Analysts.
- ![SkillvsSalary](notebooks/images/SkillsvsSalaryforSDA.png)

### 4. Top- 5 Skills Analysis per month in both roles 

Identify the highest 5 skills Trends based Monthly analysis .

**Visualizations:**
- Top-skills for Data Analysts.
- ![Topskills](notebooks/images/TopskillsforDA.png)
- Top skills for Senior Data Analysts.
- ![Topskills](notebooks/images/TopskillsforSDA.png)


### 5. Median Salary Distribution

Explore and compare the distribution of median yearly salaries across both job roles.


**Visualizations:**
- Median salary distribution for Data Analysts.
- ![MedianSalaries](notebooks/images/Disof_MedSalaryDA.png)
- Median salary distribution for Senior Data Analysts.
  ![MedianSalaries](notebooks/images/Disof_MedSalarySDA.png)

### 6. Job Demand Analysis

Analyze the demand for Data Analyst and Senior Data Analyst roles and explore the skills required in the US job market.

**Notebook:** [Job_Demand.ipynb](notebooks/Job_Demand.ipynb)

## Key Questions

1. What are the salary distributions for Data Analyst and Senior Data Analyst roles?
2. What are the most in-demand skills for each role?
3. Which skills offer the highest median salaries?
4. How do skill requirements differ between the two positions?
5. Is there a relationship between the number of required skills and median salaries?
   ### Business Insights

1. **SQL Dominates Skill Demand:** SQL is the most Likelihood requested skill for both Data Analyst and Senior Data Analyst roles, highlighting its importance as a core technical skill across both career levels.

2. **Similar Python and Tableau Demand in December:** In December, Python and Tableau show the same job-posting percentage within each role, indicating similar demand for these two skills at the end of the year.

3. **SAS Has the Lowest Demand:** SAS is the lowest Likelihood requested skill in both Data Analyst and Senior Data Analyst job postings among the skills analyzed.

4. **January Shows the Highest Demand:** January records the highest demand for both job postings and skills during the first quarter, suggesting a strong start to the year for data analytics hiring.

5.**Salary Growth with Seniority:** Senior Data Analysts earn a higher median annual salary ($110K) than Data Analysts ($90K) in the United States, representing a 22.2% salary increase. This highlights the financial benefits of career progression and developing advanced data analytics skills and experience.

### Business Implications

- Job seekers should prioritize SQL when preparing for either role.
- Python and Tableau are relevant skills across both career levels.
- SAS may be a lower priority compared with the other analyzed skills.
- Job seekers may benefit from preparing their applications and technical skills before January, when hiring activity is strongest.
- Data Analysts can increase their earning potential by pursuing senior-level positions and developing advanced analytical, technical, and problem-solving skills. Investing in continuous learning and gaining practical experience can support career advancement and higher salary opportunities.
   

## Conclusion

This project provides insights into the US data analytics job market by examining salary trends, skill demand, and salary differences across Data Analyst and Senior Data Analyst positions. It highlights the skills that are most in demand and those associated with higher salaries.
