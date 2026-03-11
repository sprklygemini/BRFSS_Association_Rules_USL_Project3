---
title: "Readme"
author: Rana Al Shwayat
output: html_document
---

# BRFSS Association Rules Analysis

## Project Overview

This project applies **association rule mining** to the **Behavioral Risk Factor Surveillance System (BRFSS) dataset** to discover relationships between health behaviors, demographic characteristics, and lifestyle factors.

Using techniques such as **Apriori-based association rule mining**, the analysis identifies frequent patterns and co-occurring attributes within the survey data. Association rules are widely used in data mining to uncover hidden relationships in large datasets.

The BRFSS dataset is a large-scale health survey conducted by the Centers for Disease Control and Prevention (CDC), collecting information about health-related behaviors, chronic health conditions, and preventive services across the United States.

Dataset source:  
https://www.cdc.gov/brfss


---

## Methods Used

- Data preprocessing and cleaning  
- Frequent itemset mining  
- Apriori algorithm  
- Association rule generation  
- Rule evaluation using support, confidence, and lift  

---

## Tools and Libraries

This project was implemented in **R** using:

- tidyverse  
- arules  
- arulesViz  
- dplyr  
- ggplot2  

The **arules package** provides infrastructure for mining association rules and frequent itemsets in R.  
Source: https://cran.r-project.org/package=arules

---

## Notes

The raw BRFSS dataset is not included in this repository due to file size limitations. To reproduce the analysis, download the dataset from the official CDC BRFSS website and place it in the `data/` folder.