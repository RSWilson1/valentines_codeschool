# Valentine's Day Flower Buying: Coding Task (Bioinformaticians)

## Overview

A flower shop has to choose the **5 flowers** to feature for Valentine's Day from **20 flowers** it could buy.
The owner uses three simple buying rules. A flower must:

1. be **in season in February**
2. **last at least 7 days** in a vase
3. have **sold at least 1,000 stems** last Valentine's Day

Your job is to write Python that cleans the data and applies these rules, then reports which flowers pass.

The data and the rules are invented for this exercise. They are not real shop data or horticultural advice.

Afterwards we will compare your answers with colleagues who tried the same questions using an AI tool, and look at where
the answers agree, where they differ and why.

## Files

**`valentines_flowers.csv`** has one row per flower. Keep it in the same folder as your script.

| Column | Meaning |
| --- | --- |
| flower_id | Code for the flower, F01 to F20 |
| flower | Name of the flower |
| colour | Main colour |
| season | Months the flower is available, for example `Jan-Mar`, or `Year-Round` |
| valentines_sales | Stems sold last Valentine's Day |
| vase_life_days | Days a cut stem lasts in a vase |
| cost_gbp | Cost per stem in pounds (not used in the rules) |

The file is untidy. Finding the problems is part of the task.

## What you need

- Python 3 and pandas
- A text editor or code editor. Write your code in a `.py` file, for example `valentines.py`, and run it with
  `python3 valentines.py` from the folder that holds the CSV file.
- In a script, nothing is shown unless you print it. Use `print()` to see what your code is doing.

## Tasks

Aim for about 45 minutes on Tasks 1 to 3. Tasks 4 and 5 are extensions.

### Task 1: Inspect and clean the data

1. Load the file. Look at its columns, data types, missing values and duplicate rows. Write down every problem you find.
2. Make `valentines_sales` a whole number and `cost_gbp` a decimal number.
3. Tidy `flower` and `colour` so each value is written one way.
4. Make `season` consistent: one kind of dash, and one way of writing `Year-Round`.
5. Remove duplicate rows.

Hint: remove symbols such as `,` and `£` before converting a column to a number. Think about the order of your cleaning
and de-duplicating steps.

### Task 2: Is it in season in February?

1. Write a function `in_season(season, month=2)` that returns `True` or `False`.
   A season is a start month and an end month, such as `Jan-Mar`. `Year-Round` is always in season.
2. Some seasons run over New Year, such as `Dec-Apr`. Make sure those work.
3. Test your function with `assert` statements. For February, `Dec-Apr`, `Oct-Feb` and `Feb-Oct` should be true, and
   `Aug-Jan` and `Apr-Jun` should be false.
4. Use it to add an `in_feb` column to the flowers table, and print how many flowers are in season.

Hint: turn month names into numbers with a dictionary. If the start month is not after the end month, the month is in
season when it falls between them. Otherwise the season wraps around the end of the year.

### Task 3: Apply the buying rules

1. Keep the flowers that pass all three rules. Be careful with "at least": it means greater than or equal to.
2. Print how many flowers pass, and which ones.
3. Put the rules in a function, `apply_rules(data, min_vase=7, min_sales=1000)`, so you can reuse it.

Hint: a flower with a missing value fails the rule for that value. Combine conditions with `&` and put each one in brackets.

### Task 4 (extension): What if the rules change?

Run `apply_rules` twice: once with a vase life of at least 10 days, and once with sales of at least 1,500 stems.
How many flowers pass each time, and which ones?

### Task 5 (extension): Why did each flower fail?

Add a `reason` column that says why each flower was rejected (for example "not in season", "vase life too short",
"sales too low", or "vase life missing"), or `PASS` if it was kept. Print the table sorted by flower name.

## Finally

Write down your answers as you go (how many flowers after cleaning, how many are in season, which flowers pass the
rules). We will use them in the comparison session.
