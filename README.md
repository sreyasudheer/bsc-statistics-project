# An Analytical Study on the Impact of Polycystic Ovarian Syndrome (PCOS) on Women's Quality of Life

This repository contains the dataset, R scripts, graphical visualizations, and analytical documentation for the B.Sc. Statistics project completed at **Vimala College (Autonomous), Thrissur**, affiliated to the University of Calicut.

---

## Abstract & Project Overview

Polycystic Ovarian Syndrome (PCOS) is one of the most common endocrine disorders affecting women of reproductive age worldwide. Characterized by a complex interplay of hormonal imbalances, metabolic disruptions, and morphological changes, it significantly influences women's health and quality of life[cite: 3]. 

This project utilizes secondary survey data sourced from Kaggle (originally gathered across 10 distinct hospitals in Kerala, India) to evaluate the statistical relationships between PCOS diagnosis, clinical symptoms, anthropometric measures, and lifestyle habits[cite: 3].

---

## Key Objectives

1. **Exploratory Data Analysis**: Study the general behavior and distribution of variables related to PCOS using graphical methods[cite: 3].
2. **Menstrual Regularity**: Investigate the association between PCOS diagnosis and menstrual irregularity using Chi-Square tests[cite: 3].
3. **Lifestyle & Exercise**: Analyze whether different exercise habits have a significant association with menstrual regularity[cite: 3].
4. **Anthropometric Comparison**: Compare Body Mass Index (BMI) distributions between women with and without PCOS utilizing non-parametric testing[cite: 3].
5. **Dietary Preferences**: Test the association between fast-food consumption habits and PCOS diagnosis[cite: 3].
6. **Predictive Modeling**: Model the probability of a PCOS diagnosis using a multivariable **Logistic Regression** framework[cite: 3].

---

## Methodology & Statistical Techniques

* **Software & Tools**: R programming language (leveraging `ggplot2` for graphical rendering) and Microsoft Excel[cite: 3].
* **Graphical Summaries**: Bar plots, histograms, and comparative grouped charts illustrating age distribution, BMI symmetry, and symptom prevalence[cite: 3].
* **Hypothesis Testing**:
  * **Pearson's Chi-Square Test**: Used for evaluating categorical associations (e.g., PCOS vs. menstrual regularity, fast-food habits, and exercise patterns)[cite: 3].
  * **Wilcoxon Rank-Sum Test**: Applied for comparing BMI differences between groups due to non-normality in continuous distributions[cite: 3].
* **Multivariable Logistic Regression**: Modeled the log-odds of a positive PCOS outcome based on clinical symptoms and physiological counts[cite: 3].

---

## Summary of Key Findings

| Analysis Type | Independent Variable(s) | Statistical Test | p-value | Conclusion / Key Insight |
| :--- | :--- | :--- | :---: | :--- |
| **Association** | Menstrual Irregularity | Chi-Square Test | $< 2.2 \times 10^{-16}$ | Highly significant association; women with PCOS face higher rates of irregular cycles[cite: 3]. |
| **Association** | Exercise Routines | Chi-Square Test | 0.929 | No significant association found between exercise types and menstrual regularity in this cohort[cite: 3]. |
| **Group Comparison** | Body Mass Index (BMI) | Wilcoxon Rank-Sum | $6.50 \times 10^{-5}$ | Significant difference in BMI levels between women with and without PCOS[cite: 3]. |
| **Association** | Dietary Habits (Fast Food) | Chi-Square Test | $< 2.2 \times 10^{-16}$ | Significant relationship observed between fast-food consumption and PCOS diagnosis[cite: 3]. |

### Logistic Regression Model Highlights
* **High Significance ($p < 0.001$)**: Irregular menstrual cycles, weight gain, hair growth (hirsutism), skin darkening (acanthosis nigricans), and right-ovary follicle count ($No(R)$) emerged as powerful predictors[cite: 3].
* **Odds Ratios (OR)**: 
  * Individuals with **irregular cycles** have roughly **4.88 times** higher odds of having PCOS[cite: 3].
  * Each unit increase in **right-ovary follicle count** increases the odds of PCOS by **55.8%**[cite: 3].
  * Symptoms like **hair growth** and **weight gain** show elevated odds ratios of **5.76** and **4.35**, respectively[cite: 3].

---

## Project Team

* **Malavika S** (VMAVSST007)
* **Megha K** (VMAVSST008)
* **Jusaila P S** (VMAVSST006)
* **Uthara K U** (VMAVSST032)
* **Sreya Sudheer** (VMAVSST035)

* **Institution**: Department of Statistics, Vimala College (Autonomous), Thrissur, Kerala
* **Project Guide**: Dr. Preethi John (Assistant Professor)
* **Head of Department**: Dr. Jismi Mathew
