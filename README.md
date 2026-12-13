# AI Assistant Performance and User Behaviour Analysis

## Project Overview

This project explores the performance of an AI assistant by analysing conversation outcomes, task completion, response time, user ratings, and escalation patterns.

The objective is to understand where the assistant performs well, identify areas that may need improvement, and translate data patterns into practical recommendations.

**Tool:** Microsoft Excel  
**Project Type:** Exploratory Data Analysis  
**Dataset:** Simulated conversation dataset (1,000 records)  
**Analysis Period:** September–November 2026

## Business Questions

The analysis was guided by the following questions:

1. How effectively does the assistant respond to user queries?
2. Do successful responses consistently result in task completion?
3. Which query categories have weaker performance?
4. Is response time associated with differences in user experience and task outcomes?
5. Which categories show higher escalation rates and may need further investigation?

## Key Findings

### 1. Response Success Does Not Always Mean Task Completion

- Overall response success rate: **81.80%**
- Overall task completion rate: **74.10%**
- Among successful responses, **86.06%** resulted in task completion.
- 114 conversations were marked successful even though the task was not completed.

This highlights the importance of measuring task completion alongside response success.

### 2. Technical Issues Showed the Weakest Performance

Technical Issues recorded:

- Lowest response success rate: **68.64%**
- Lowest average user rating: **3.60/5**
- Longest average response time: **8.34 seconds**
- Lowest task completion rate: **66.27%**

These patterns suggest that technical queries deserve closer investigation.

### 3. Escalations Were Not Distributed Evenly

Process Guidance had the highest escalation rate at **17.65%**.

This may indicate that some process-related queries require additional support or clearer guidance. Further investigation would be needed to identify the reasons.

### 4. Longer Response Times Were Associated with Weaker Outcomes

| Response Time Group | Success Rate | Task Completion Rate | Average Rating |
|---|---:|---:|---:|
| Fast (≤5 sec) | 88.56% | 76.40% | 3.95 |
| Moderate (>5–8 sec) | 78.33% | 72.91% | 3.85 |
| Slow (>8 sec) | 74.32% | 71.58% | 3.58 |

The observed pattern shows weaker outcomes among conversations with longer response times. This does not establish that response time causes lower performance; query complexity and other factors may also contribute.

## Recommendations

- Investigate conversations where a response was marked successful but the task was not completed.
- Review recurring Technical Issues queries and identify possible troubleshooting gaps.
- Examine Process Guidance queries with high escalation rates.
- Study response time alongside query category and complexity.
- Track response success, task completion, user ratings, and escalations as separate performance measures.

## Tools and Techniques

- Microsoft Excel
- Data cleaning and preparation
- PivotTables and PivotCharts
- Excel formulas and KPI calculations
- Slicers and Timeline filters
- Interactive dashboard creation
- Exploratory data analysis

## Dataset and Limitations

The dataset used in this project is simulated and contains 1,000 conversation records. It is intended for learning and portfolio demonstration, not as evidence of the performance of a real AI assistant.

The analysis identifies patterns and relationships in the data. It does not establish causal relationships or prove the underlying reasons for performance differences.

User ratings are available for 901 conversations; 99 records have no submitted rating. Missing ratings were not treated as zero.

## Workbook Structure

The Excel workbook is organised into six worksheets:

| Worksheet | Purpose |
|---|---|
| `Raw Data` | Contains the simulated conversation-level dataset |
| `Data_Dictionary` | Defines dataset fields, data types, examples, and notes |
| `Metric_Guide` | Documents KPI definitions, formulas, and calculation rules |
| `Analysis` | Presents summary metrics, category-level analysis, and outcome comparisons |
| `Pivot_Analysis` | Contains PivotTables used for interactive analysis |
| `Dashboard` | Presents key performance indicators and interactive charts |

## Dashboard Preview

![AI Assistant Performance Dashboard](images/dashboard.png)

## Supporting Analysis

### Category-wise Performance

![Category Analysis](images/category_analysis.png)

### Response Time Analysis

![Response Time Analysis](images/response_time_analysis.png)

### Task Completion and Response Status

![Task Completion Analysis](images/task_completion_analysis.png)

## Repository Contents

- `README.md` — Project overview, findings, and recommendations
- `AI_Assistant_Performance_Analysis.xlsx` — Interactive Excel workbook
- `images/` — Dashboard and supporting analysis screenshots
- `report/` — Detailed project case study (to be added)

## Detailed Project Report

For a detailed explanation of the business questions, analytical approach, findings, recommendations and limitations, see the full project case study.

[View the Detailed Project Case Study (PDF)](report/AI_Assistant_Performance_Case_Study.pdf)

## Conclusion

This analysis demonstrates how conversation-level data can be used to evaluate AI assistant performance from multiple perspectives. Looking beyond response success to task completion, user ratings, response time, and escalations provides a more rounded view of performance and helps identify areas for further investigation.
