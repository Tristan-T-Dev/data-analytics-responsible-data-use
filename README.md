# Data Analysis Plan: Family-Owned Sari-Sari Store

**Introduction to Data Analytics and Responsible Data Use** · Day 1
DICT SPARK Scholar Program · CALABARZON (Region 4A), Philippines

**Author:** Tristan Jay B. Triñanes

---

## Overview

This repository holds my Day 1 learning output: a data analysis plan for a small, family-owned sari-sari store. I wrote the plan before touching any data. It covers what the business needs, how the analysis will be done, and how people and records are protected.

The plan follows the first phase of CRISP-DM (business understanding) and puts responsible data use at the center.

## The Business Question

> **Which products are selling slowly, and should the store reduce or stop ordering them?**

The store owner has a problem: some products sit unsold for long periods, tying up shelf space and money. The plan narrows this broad issue into something measurable.

| | |
|---|---|
| **Measure** | Total units sold per product |
| **Scope** | All products in the store |
| **Period** | Last 12 weeks (31 Aug to 22 Nov 2026) |
| **Decision** | Which products to restock less or discontinue |

## What the Plan Covers

1. **Client business profile:** the organisation, customers, channels, products, data held, and the owner's decision.
2. **Request clarification:** the vague issue turned into a specific question, with assumptions to confirm with the owner. For example, low sales do not automatically mean a product should be dropped.
3. **SMART check, objective and success measure:** identify the 10 slowest-selling products and produce a ranked list with restocking recommendations before the next order.
4. **Analysis level:** descriptive (lowest-selling products) and diagnostic (price, category, availability). Predictive analysis is not needed.
5. **CRISP-DM lifecycle:** business understanding, data understanding, data preparation, modelling, evaluation and deployment, each tied to a concrete step.
6. **Privacy:** use only the store's own sales and inventory records, leave out customer names, phone numbers and addresses, and password-protect the spreadsheet.
7. **Fairness:** compare product groups (snacks, beverages, canned goods, toiletries, household) on the same metric, and warn against drawing conclusions too quickly.
8. **Transparent reporting:** a sample statement of findings that says what is known and what is not yet known.
9. **Safe use of AI:** a role + context + task prompt, a verification plan, and a disclosure statement.

## Additional Learnings

- **Stockout bias:** low sales do not always mean low demand, because a product that is out of stock cannot sell.
- **Inventory turnover:** shows how quickly stock sells relative to the stock held, which helps spot products that tie up capital.
- **ABC analysis:** ranks products by their share of inventory consumption value so the owner can prioritise attention.

## Responsible Data Use

- No customer personal information is used or pasted into AI tools.
- Calculations are checked against the original sales records, starting with one product calculated by hand.
- AI-generated code is reviewed and tested before use.
- AI assistance is disclosed, and I remain responsible for the final analysis.

## Files

| File | Description |
|---|---|
| [`Data_Analysis_Plan.pdf`](Data_Analysis_Plan.pdf) | The completed plan (7 pages) |

## Notes

- The store and data in this plan are a learning scenario from the program. No real customer data is included.
- This is a plan only. The analysis itself has not been run, and the figures in the sample reporting statement are illustrative.

## About the Program

Completed as part of Day 1 of the DICT SPARK Scholar Program (Data Analytics and Visualisation).
