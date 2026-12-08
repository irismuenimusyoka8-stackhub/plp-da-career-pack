# Data Analytics Interview Preparation

## Technical Questions

### 1. Explain a `LEFT JOIN` and when you would use it instead of an `INNER JOIN`.
A `LEFT JOIN` returns **all rows from the left (primary) table** and matching rows from the right table; where there is no match, columns from the right table appear as `NULL`. An `INNER JOIN` keeps only rows that match in both tables. I use a `LEFT JOIN` whenever I cannot risk dropping records from the base table—for example, joining `customers` to `orders` to identify registered customers with zero completed purchases, or auditing for unmatched foreign keys.

### 2. How do you handle missing data?
First, I measure the percentage of missing values per column and check whether missingness is random or structural. If missingness is negligible and random, dropping rows is safe; if a blank has domain meaning (such as `discount_pct` missing where no discount was applied), I impute `0.0`; for skewed numeric variables, median imputation avoids outlier distortion while preserving sample size. Every rule is recorded in a cleaning log so transformations remain transparent and reproducible.

### 3. Mean versus median: when do you use each?
The **mean** is the arithmetic average and is sensitive to extreme outliers, whereas the **median** is the 50th percentile (middle value) and resists skewness. Because order amounts, customer spend, and handling times are typically right-skewed, I report the **median** (paired with IQR) to describe a typical record, and use the **mean** when additive totals matter (such as total revenue divided by order count) or when data is roughly symmetric.

### 4. What does a p-value mean in a hypothesis test?
Assuming the null hypothesis ($H_0$) is true—such as no difference in mean net revenue between discounted and full-price order lines—the **p-value** is the probability of observing a test statistic at least as extreme as the sample result purely by chance. When $p < 0.05$, we reject $H_0$ at the 5% significance level. Because a small p-value does not automatically prove large practical impact, I always evaluate effect size and business margin alongside statistical significance.

### 5. How would you investigate a sudden drop in sales?
1. **Validate data integrity:** Confirm ETL jobs, checkout logs, and status filters (`Completed` vs. `Cancelled`/`Returned`) are intact with no missing dates or duplicate ingestion issues.
2. **Isolate by segment:** Slice sales by exact date/hour, region, product category, and acquisition channel to see whether the drop is company-wide or localized.
3. **Decompose key drivers:** Break revenue into **active buyers**, **order conversion/completion rate**, and **average order value (AOV)** to pinpoint which component fell.
4. **Check operational & external triggers:** Review stockouts, ended promotions, pricing changes, or payment gateway friction, then recommend targeted fixes.

---

## Behavioural Questions (STAR Method)

### Story 1: Improving Clarity and Reducing Disputes in Quality Evaluations
* **Situation:** While evaluating customer service interactions in a Quality Assurance role, written evaluation feedback that lacked clear rubric context or specific positive examples occasionally triggered avoidable agent disputes during coaching and calibration.
* **Task:** I needed to make quality feedback clearer, objective, and actionable so agents understood both what met standards and how to close performance gaps.
* **Action:** I updated my feedback structure to lead with specific positive reinforcement tied directly to rubric criteria and concrete interaction timestamps, and aligned scoring expectations during calibration sessions with Team Managers.
* **Result:** Coaching discussions became more constructive and focused on skill improvement, reducing unnecessary scoring disputes and improving alignment across evaluations.

### Story 2: Structured Goal Setting in Workplace Mentoring
* **Situation:** While mentoring a junior colleague through a structured three-month workplace program alongside daily operational targets, she needed support balancing work pressure, meeting performance targets, and preparing for job interviews.
* **Task:** My responsibility was to guide her progress in a supportive, mentee-led way without adding extra overwhelm.
* **Action:** I prepared tailored discovery questions to uncover her biggest blockers and broke her goals down into realistic, trackable SMART milestones covering daily target habits, workload prioritization, and mock interview practice.
* **Result:** She built a consistent routine for managing workload pressure and interview preparation, demonstrating measurable progress across check-ins.
