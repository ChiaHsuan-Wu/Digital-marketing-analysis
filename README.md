# Digital-marketing-analysis
A data analysis project predicting digital marketing conversion rates and providing business insights.
# 📊 Digital Marketing Conversion Analysis & A/B Testing

## Project Overview
This project analyzes a digital marketing dataset containing 8,000 customer records to identify the key drivers of marketing conversions. Moving beyond basic descriptive statistics, this analysis utilizes Exploratory Data Analysis (EDA), customer profiling, and A/B testing to generate actionable business recommendations. 

The ultimate goal is to optimize marketing ROI by shifting focus from traditional demographic targeting to behavior-driven engagement strategies.

## Core Business Objectives
1. **Channel Efficiency:** Identify which marketing channels yield the highest conversion rates and best Cost-Performance (Ad Spend) ratio.
2. **Customer Profiling:** Discover the distinct characteristics between users who converted and those who did not.
3. **Campaign Strategy (A/B Testing):** Statistically verify if different campaign types (Awareness vs. Retention) significantly impact conversion outcomes.

## Tools & Technologies Used
* **Language:** Python
* **Data Manipulation:** pandas
* **Data Visualization:** matplotlib, seaborn
* **Statistical Analysis:** SciPy (Independent Two-Sample T-test)

## Key Business Insights

### 1. Exceptionally High Baseline Conversion
* The dataset exhibits an overall conversion rate of **87.65%**, suggesting these are highly pre-qualified leads (e.g., retargeting audiences). 
* **Implication:** The strategic focus must shift from "who will buy" to "optimizing acquisition costs" and "retaining the bottom 12%."

### 2. Consistent Channel Performance
* Conversion rates across all channels (Email, SEO, Social Media, Referral, PPC) are remarkably uniform, ranging tightly between 86.8% and 88.3%.
* Average Ad Spend is also equally distributed (~$5,000 per channel).
* **Implication:** The company currently maintains a highly balanced omnichannel strategy with consistent ROI across the board.

### 3. Engagement Trumps Demographics (The 12% Churn)
* When profiling Converters vs. Non-Converters, traditional demographics (`Age` and `Income`) showed nearly **0% difference**.
* However, behavioral metrics revealed massive gaps: Converters had significantly more `WebsiteVisits`, higher `PagesPerVisit`, and spent more `TimeOnSite` (7.93 mins vs. 6.26 mins).
* **Implication:** Targeting by age/income is inefficient here. Marketing efforts must prioritize UI/UX improvements to keep users engaged on the site longer.

## A/B Testing Results
An A/B test was conducted to evaluate the performance of 'Awareness' vs. 'Retention' campaigns.
* **Group A (Awareness) Conversion:** 85.56%
* **Group B (Retention) Conversion:** 85.82%
* **p-value:** 0.8152

**Conclusion:** With a p-value > 0.05, we fail to reject the null hypothesis. The minor difference in conversion rates is entirely due to random variance. 

## Final Strategic Recommendations
1. **Stop Debating Campaign Types:** Do not waste resources split-testing 'Awareness' vs. 'Retention' for this specific funnel segment, as they yield statistically identical results.
2. **Invest in On-Site Experience:** Reallocate budgets toward website optimization, personalized recommendations, and reducing page load times. Engagement is the true driver of conversion for this audience.
