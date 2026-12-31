# 📊 Analysis of the project
**Author:** Monica kandoni | **Course:** Data Analytics Foundation (CompTIA Data+) | **Status:** 🟡 In Progress

## 📑 Table of Contents
1. [Project Overview & Business Problem](#1-project-overview--business-problem)
2. [Dataset Description & Governance](#2-dataset-description--governance)
3. [Key Business Questions](#3-key-business-questions)
4. [Capstone Progress Tracker](#4-capstone-progress-tracker)
5. [Tools & Technologies Used](#5-tools--technologies-used)
6. [Key Findings & Visuals](#6-key-findings--visuals)
7. [Executive Recommendations](#7-executive-recommendations)

## 1. Project Overview & Business Problem
> A fictitious US office-supply, furniture and technology retailer grew annual sales from about $484,000 in 2014 to $733,000 in 2017, yet kept only about 12.5 cents of profit per sales dollar over the four years. Losses are concentrated in certain places: order lines discounted more than 20% lost about $135,000 in total, and Furniture earned a 2.5% margin compared with about 17% for the other two categories. Leadership needs to know **where discounting and product mix are eroding profit, and what pricing or discount policy changes would improve margin without giving up too much revenue.**

Superstore is a retail business that sells different products across several regions in the United States. Although the company generates sales, not all products and regions are equally profitable. Some products may generate high sales but low profits, while discounts may reduce overall profitability. The purpose of this project is to analyze sales data using Python to identify profitable products, compare regional performance, and understand how discounts affect profits. This analysis will help the company make better business decisions and improve profitability.

## 2. Dataset Description & Governance
* **Source:** [https://www.kaggle.com/datasets/vivek468/superstore-dataset-final]
* **Dimensions:** [9994 rows x 21 columns]
* **Cleaning Notes:** No missing values. Order and ship dates were converted from text to real dates, and ZIP codes were stored as text to restore leading zeros. One repeated order line was kept because it does not affect the results. All 9,994 rows were used.
* **Privacy Notes:** No real personal information (PII) is exposed. The company is fictitious, and the customer name column was removed before analysis.

## 3. Key Business Questions
**Overall question:** Which sub-categories, regions, and customer segments account for the largest losses? (Tables, Bookcases and Supplies lose money overall.)

1. **Group comparison:** Which product sub-categories and regions have the lowest total profits?
2. **Relationship:** What is the relationship between discounts and profit?
3. **Trend / driver:** How does profitability change across customer segments and product sub-categories?

## 4. Capstone Progress Tracker
- [x] **Session 101:** GitHub repository, README.md, and Google Colab set up
- [x] **Sessions 5 to 7:** Dataset chosen, business questions, cleaning and EDA notebook
- [x] **Sessions 8 to 10:** Descriptive statistics and hypothesis tests
- [ ] **Sessions 13 to 15:** Charts, segmentation, and BI dashboard link
  - [x] Charts
  - [x] Customer segmentation (K-Means clustering)
  - [ ] BI dashboard link
- [ ] **Sessions 17 to 18:** Executive recommendations and final polish
  - [x] Draft recommendations (in the notebook, Step 11)
  - [ ] Final recommendations in Section 7

## 5. Tools & Technologies Used
* **Python (Google Colab):** pandas, numpy, seaborn, matplotlib, scipy, scikit-learn
* **Other tools:** SQL, R / Posit Cloud, Looker Studio
* **Version control:** GitHub ([@kandonimonica](https://github.com/kandonimonica))

## 6. Key Findings & Visuals
Full analysis: [EDA_Capstone_Tutorial_Worksheet.ipynb](EDA_Capstone_Tutorial_Worksheet.ipynb)

**In one sentence:** profit is lost mainly on order lines discounted by more than 20%.

![One-page summary of the key findings](figures/11_key_findings_summary.png)

### Question 1: Which sub-categories and regions have the lowest total profit?
* **Tables (-$17,725), Bookcases (-$3,473) and Supplies (-$1,189)** are the only sub-categories that lose money overall.
* **Central** is the lowest-profit region: $39,706 in profit, a margin of 7.9%, compared with 14.9% in West.

![Total profit by sub-category](figures/03_profit_by_subcategory.png)

![Total profit and profit margin by region](figures/04_profit_by_region.png)

### Question 2: What is the relationship between discounts and profit?
* **Higher discounts go with lower profit.** The correlation between discount and profit margin is -0.86.
* Order lines discounted by **more than 20%** are 13.9% of all lines, but account for **89% of the dollars lost**. Together they lost $135,376.
* With no discount, no order line lost money. Above 40% off, every order line did.

![Profit and loss rate by discount band](figures/05_profit_by_discount_band.png)

### Question 3: How does profitability change across customer segments and sub-categories?
* **Product matters more than customer type.** Margins vary by 53 points across sub-categories, but by only 2.5 points across segments (Consumer 11.5%, Corporate 13.0%, Home Office 14.0%).
* **Tables lose money in all three segments.** Bookcases and Supplies lose money only with Consumer customers.

![Profit margin by segment and sub-category](figures/08_margin_heatmap.png)

### Connecting the dots
* **Tables and Bookcases are profitable when discounts are 20% or less.** Supplies is the exception: it loses money without any discount above 20%.
* **Central discounts 27.7% of its order lines by more than 20%**, more than any other region.

![Profit at discounts of 20% or less, compared with more than 20%](figures/09_losses_and_deep_discounts.png)

### Hypothesis tests: could these patterns be luck?

| Test | Question | Result |
|---|---|---|
| Welch's t-test | Do discounts above 20% have a different average margin? | **Yes.** 26.7% vs. -78.4% per order line (p < 0.001) |
| ANOVA | Does margin differ by sub-category? | **Yes.** Product explains about 21% of the differences (p < 0.001) |
| ANOVA | Does margin differ by customer segment? | **Not clearly** (p = 0.055). A second test gave p = 0.008, but segment explains only about 0.1% of the differences |
| Chi-square | Is region related to deep discounts? | **Yes.** Central has about twice as many deep-discount lines as expected (p < 0.001) |

*These are averages of each order line's own margin, so they differ from the overall margins above, which divide total profit by total sales.*

![Hypothesis test results](figures/12_hypothesis_tests.png)

### Customer groups found with clustering
K-Means grouped the 793 customers by total sales and average discount.

| Group | Customers | Average sales | Average discount | Average profit |
|---|---|---|---|---|
| Big spenders | 110 | $7,953 | 13.7% | $1,253 |
| Steady regulars | 411 | $2,118 | 10.2% | $345 |
| Discount-heavy | 272 | $2,029 | 25.0% | $25 |

* **Steady regulars and discount-heavy customers spend about the same, but the discount-heavy group brings in almost no profit.** It is 34% of customers and 2.4% of profit.

![Customer groups and average profit per customer](figures/14_customer_groups.png)

### Limits
* The company is fictitious, so these findings demonstrate the method and are not facts about a real retailer.
* Discounts and losses happen together, but this analysis does not prove that discounts cause the losses. The hypothesis tests rule out luck, not other explanations.
* The number of customer groups and their names are judgment calls, and customers near a border could fit either group.

## 7. Executive Recommendations
*(Add 3 data-backed actions in Sessions 17 to 18.)*
