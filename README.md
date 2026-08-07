# 📊 RFM Segmentation and Customer Insight Analysis

An end-to-end data analytics project performing **RFM (Recency, Frequency, Monetary) Analysis** on urban retail transactional data to evaluate customer behavior, identify churn risks, uncover product affinities, and optimize regional marketing strategies.

---

## 📌 Project Overview

Businesses often struggle with blanket marketing strategies that treat all customers identically, leading to low conversion rates, wasted ad spend, and avoidable customer churn. 

This project bridges that gap by segmenting 1,000 retail transaction records into distinct behavioral cohorts—ranging from high-value **Champions** to high-risk **Can't Lose Them** customers. By analyzing purchasing cadence, product performance across demographics, and localized revenue streams, this analysis delivers actionable, data-driven frameworks to maximize Customer Lifetime Value (CLV).

---

## 🛠️ Tech Stack Used

| Technology | Logo / Icon | Description & Purpose |
| :--- | :---: | :--- |
| **Python** | <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/python/python-original.svg" width="30" height="30"/> | Core programming language used for script automation and data manipulation. |
| **Pandas** | <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/pandas/pandas-original.svg" width="30" height="30"/> | Data cleaning, structure transformation, aggregation, and RFM quantile scoring. |
| **NumPy** | <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/numpy/numpy-original.svg" width="30" height="30"/> | Vectorized mathematical operations and numerical array computations. |
| **Matplotlib** | <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/matplotlib/matplotlib-original.svg" width="30" height="30"/> | Baseline visualization framework for generating frequency distributions and plots. |
| **Seaborn** | <img src="https://user-images.githubusercontent.com/27070324/214228054-ec05455d-1100-4762-8dcb-1d2a45020937.png" width="30" height="30"/> | Statistical graphics, customized gradient charts, and distribution plots. |
| **Jupyter Notebook** | <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/jupyter/jupyter-original-wordmark.svg" width="30" height="30"/> | Interactive development environment for exploratory data analysis (EDA). |

---

## 💡 Core Insights

* **The Revenue Engine (~40% Revenue):** **Champions** (154 customers) and **Loyal Customers** (202 customers) generate **$202,605 (~40%) of total business revenue**, proving that top-tier engagement drives the core commercial pipeline.
* **Massive Churn Exposure (~30% Revenue):** Over **$156,000 (30% of total revenue)** is tied to slipping cohorts (*At Risk* and *Can't Lose Them*), representing an immediate risk zone for revenue leakage.
* **Day-of-Week Shopping Windows:**
  * **Champions & New Buyers** peak between **Friday evening and Saturday afternoon** (weekend splurge/discovery).
  * **Loyal Customers** demonstrate a steady mid-week purchasing routine peaking on **Tuesdays**.
  * **At-Risk Cohorts** drop off precipitously on **Thursdays** if unengaged.
* **Geographic Dynamics:** **Tokyo** is the largest revenue anchor ($139k total revenue), while **Paris** shows declining recency scores (< 3.0 average), signalling regional friction or logistics delays.
* **Product Stickiness:** **Product B** acts as a high-retention catalyst heavily favored by *Champions*, whereas **Product A** serves as a broad entry-level product with high churn-split potential.

---

## 🎯 Strategic Recommendations

1. **Optimize Social Ad Budgets (Weekend Push):**
   Reallocate **60%–70% of social media ad spend** to target Friday evenings through Saturday afternoon to capture initial intent from new buyers and weekend spend surges.
2. **Automated Thursday Morning Win-Back Email Sequence:**
   Deploy time-triggered win-back email workflows (offering limited-time 15% incentives) to **At-Risk** profiles on **Thursday mornings at 9:00 AM** right before their weekend engagement drops off.
3. **Product Bundling Tactics:**
   Establish dynamic checkout cross-sell prompts bundling **Product A & Product C** as well as **Product B & Product D** to fast-track mid-tier customers into high-value repeat spenders.
4. **Targeted VIP Care (Can't Lose Them):**
   Avoid margin-eroding mass discounts for high-historical spenders; instead, deploy high-touch VIP outreach, loyalty perks, and early-access drop notifications on Thursday nights.
5. **Paris Regional Intervention:**
   Conduct operational logistics and delivery audits in Paris to resolve local delivery delays impacting customer recency.

---

## 🧠 Key Learnings & Takeaways

Through completing this project, I gained hands-on experience and a strong practical understanding of:

* **Data Cleaning & Type Wrangling:** Identified data structure anomalies, validated dataset integrity (0 missing values, 0 duplicate rows), and transformed `object` strings into native `datetime64[ns]` objects for temporal calculations.
* **Feature Engineering & Quantile Scoring:** Applied custom quantile partitioning (`pd.qcut` and rank-based tie-breakers) to compute accurate $R$, $F$, and $M$ scores (1–5) relative to the population.
* **Translating Analytics to Business Value:** Learned that data science reaches its full potential when technical outputs (e.g., Python arrays, distribution plots) are mapped into tangible commercial outcomes (e.g., retention strategies, ad spend reallocations).
* **Behavioral Segmentation:** Mastered how to look beyond high-level averages by isolating behavioral sub-groups to identify hidden operational risks like churn leakage.

---

### 📂 Repository Structure

```bash
├── code.ipynb             # Jupyter Notebook with full ETL, EDA, and RFM calculation scripts
├── Tasks.docx             # Detailed project requirements, findings, and analytical charts
└── README.md              # Project documentation
