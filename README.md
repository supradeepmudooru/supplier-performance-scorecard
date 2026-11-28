# Supplier Performance Scorecard

![Excel](https://img.shields.io/badge/Excel-217346?logo=microsoft-excel&logoColor=white)
![Procurement](https://img.shields.io/badge/Procurement-6E4B9E)
![Data: Kaggle](https://img.shields.io/badge/data-Kaggle-20BEFF)

A supplier scorecard built in Excel that rates five suppliers on delivery, quality, cost and compliance, and turns those ratings into a clear verdict on each relationship. It runs on a real dataset of 777 purchase orders rather than sample figures.

![Supplier performance scorecard](scorecard.png)

## The data
The figures come from the Procurement KPI Analysis Dataset on Kaggle: 777 purchase orders across five suppliers, placed between 2022 and 2024. The raw orders sit on the Data tab, and every number in the scorecard is calculated from them with live formulas, so the whole sheet recalculates if the underlying data changes.

## What each supplier is measured on
- Delivery: the share of orders delivered in full
- Quality: the defect rate, defective units against total units ordered
- Cost: the saving against list price, weighted by order value so larger orders carry more weight than small ones
- Compliance: the share of orders that met contract terms

## From a measurement to a score
A figure like a 7.7% defect rate carries no judgement on its own, so each KPI is converted to a 1 to 5 score against fixed bands, which are set out on the sheet. The four scores are weighted, delivery and quality at 30% each, cost and compliance at 20%, into a single score out of 5. That score then falls into a rating: green from 3.7, amber from 2.5, red below.

## What the data showed
Delta_Logistics rates red, with the weakest defect rate at 10.8% and the weakest compliance at 61%. Alpha is the strongest of the five. The more useful finding is that price barely separates these suppliers, since they all negotiate a similar discount. The real differences are in quality and compliance, and a scorecard built on cost alone would have missed them.

## Files
- `Supplier-Performance-Scorecard.xlsx`: the scorecard, with the full set of 777 orders on the Data tab

## Source
Procurement KPI Analysis Dataset by Shahriar Kabir, Kaggle.
