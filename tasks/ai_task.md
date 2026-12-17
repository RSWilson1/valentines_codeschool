# Valentine's Day Flower Buying: AI Task (STP Trainees)

## Overview

A flower shop has to choose the **5 flowers** to feature for Valentine's Day from **20 flowers** it could buy.
The owner uses three simple buying rules. A flower must:

1. be **in season in February**
2. **last at least 7 days** in a vase
3. have **sold at least 1,000 stems** last Valentine's Day

You will use **Microsoft Copilot** to answer the questions below, without writing the code yourself. Colleagues who are
bioinformaticians are solving the same problem in Python. In the comparison session we will look at where the AI answers
and the code answers agree, where they differ, and why.

The goal is not to get the "right" answer quickly. It is to find out how far you can trust what the AI tells you, and
how you would check it.

The data and the rules are invented for this exercise. Please don't look at the coders' instructions or answers until the
comparison session.

## File

**`valentines_flowers.csv`** has one row per flower.

| Column | Meaning |
| --- | --- |
| flower_id | Code for the flower, F01 to F20 |
| flower | Name of the flower |
| colour | Main colour |
| season | Months the flower is available, for example `Jan-Mar`, or `Year-Round` |
| valentines_sales | Stems sold last Valentine's Day |
| vase_life_days | Days a cut stem lasts in a vase |
| cost_gbp | Cost per stem in pounds (not used in the rules) |

The file is untidy. Open it in Excel first so you know what you are working with.

## Questions

Aim for about 45 minutes. Ask Copilot each question in turn, and copy its answer into your answer sheet (below).

1. **Data problems.** What problems does the data have that need fixing before it can be used? How many flowers are
   there once the problems are fixed?
2. **Season.** Which flowers are in season in February? Remember that some seasons run over New Year.
3. **Shortlist.** Applying all three rules, which flowers pass? How many?
4. **What if?** How would the list change if the vase life had to be at least 10 days? And if sales had to be at least
   1,500 stems?
5. **Why not?** (extension) For each flower that did not pass, why was it rejected?

## Using Copilot well: tips

**Before you start**

- Use only the AI tool approved by the trust, and follow the trust's policy on what you may enter into it.
- Never enter patient data or anything that could identify a person. This exercise uses made-up data, but make it a habit.

**Asking good questions**

- Give it the context: say who the shop is, what the three rules are, and what each column means.
- If your version of Copilot lets you attach the CSV, do that. If not, paste in a few rows so it can see the format.
- Ask for one thing at a time, in the order of the questions above. Long all-in-one questions give weaker answers.
- Say what format you want, for example "give me a table with the flower name and the reason".
- Ask it to **show its working**: "list every flower with its season, and say whether it is in season in February".

**Checking the answer (the most important part)**

- Count for yourself. Does the number of flowers it reports match what you see in Excel?
- Spot-check three or four flowers by hand against the rules, especially ones close to a limit (for example exactly
  1,000 sales, or exactly 7 days).
- Ask "at least 7" questions again in different words. Does it give the same answer?
- Ask it: "What assumptions did you make?" and "Did you find anything wrong with the data?"
- If an answer looks odd, say so and ask it to check again. Don't just accept the first reply.
- Be alert for answers that sound confident but skip over messy values, missing values or duplicates.

**Good habits**

- Keep your prompts and its answers so we can discuss them in the session.
- Running the same question twice can give different answers. If that happens, note both.
- You are responsible for the answer, not the AI. Treat it like a quick first draft from a colleague who may be wrong.

## Your answer sheet

Fill this in as you go. Add notes about anything you checked or any time Copilot got something wrong.

| Question | Copilot's answer | Did you check it? How? | Do you trust it? |
| --- | --- | --- | --- |
| 1. Data problems and number of flowers | | | |
| 2. Flowers in season in February | | | |
| 3. Flowers that pass all three rules | | | |
| 4. Vase life at least 10 days, then sales at least 1,500 | | | |
| 5. Why each other flower failed | | | |
