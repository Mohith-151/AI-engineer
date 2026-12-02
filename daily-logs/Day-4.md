# Daily Log Template
---

# Day 4: Data cleaning and merging

**Date:** 02-12-2026

---

## What I learned (3-5 bullets)
- A standard way to clean a dataset which is, identify NULL, dtypes, handle NULL and dedupe, impossible values,...
- How to find the missingness of the data coulumn/feature. MCAR, MAR, MNAR, the complex one is MNAR
- by using the missingnes how to plan to fill the null values by observing other column(MAR technique)
- for eaxmple, here the owners were missing but the descriptions hold thos data, so I imputed those to fill the NULL values
- how to use regex - exacting the texts,
- Merges and groupby

## What I built or coded today
(link to the notebook or file in this repo)
- Cleaned a messy dataset, The notebook is [Bike-resale-price](../projects/bike_resale_price.ipynb)
- and learning notebook, [Day-4](../notebooks/day-4_datacleaning.ipynb)


## What broke, and how I fixed it
- Problem: Well lots of the code is make misake and learn, the headache one is using regex
- Cause: some owner details are hidden in the description column which can be fetched using regex method
- Fix: used regex method to fetch the word which is pre-fixed of 'owner' in the description column

## One thing I still don't understand
- how to use  the asseration is use, basical the data validation process, need to learn more

## Self-test (answer without looking at notes)
1. Q: Mileage was missing more often for older, cheaper bikes. Why can't the data alone tell you whether that's MAR or MNAR? What did you decide to do, and what assumption did you write down?
   A: The data does shows the missingness of the mileage, but didn't weather the age is crt column to look, and in the age group and mileage missing of known data confirms the age is best column to observ for imputation of missing mileage column, but can not impute from price which creates dataleakage and mdel becomes baised
2. Q: Why must imputation values be computed from the train set only? Give one example from today of something you must not use to fill a feature, and say why.
   A: if we fill the missing values using the test dataset it leads to dataleakage and the model will be overfit, and perform poor in live values, and becomes baised, the same exmaple as above, to impute values from price column which creates dataleakage and model becomes baised,(one question now the owners is imputed from the owners rgt without any dataset slipt, does this also counts as dataleakage)

## Tomorrow's first task
- I skipped the data clean of other dataset and merge function as this was hectic to complete everything at once. will do when it is much required or after a week to check the knowledge of today's lessons

---
---