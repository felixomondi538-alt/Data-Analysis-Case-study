# Case Study: Kenya County Population Analysis

## The problem

Most of my portfolio work uses controlled, synthetic data — useful for demonstrating formulas cleanly, but it doesn't prove I can handle data the way it actually shows up in the real world: incomplete, inconsistently available, and occasionally missing entirely for reasons that have nothing to do with a formula error.

I wanted one project built entirely on real public data, with real gaps, to show how I'd actually approach that.

## The approach

I used Kenya's population figures from the 1999, 2009, and 2019 censuses, plus 2023 estimates, for all 47 counties — sourced from the Kenya National Bureau of Statistics (KNBS). Rather than pick a dataset I knew would be clean, I kept a known complication: **six of Kenya's 47 counties were only fully constituted after the 2010 constitutional changes**, which means they have no earlier population baseline to compare against.

That meant an early decision: what happens to a growth-rate calculation when the starting number doesn't exist? A naive formula would either throw an error or, worse, silently return something misleading. I built the growth-rate logic to explicitly catch this — counties without a 1999 baseline are labeled **"No 1999 data"** rather than showing a blank, a zero, or an error code. It's a small detail, but it's the difference between a workbook that looks finished and one that's actually trustworthy if someone else relies on it.

**Tools and formulas used:**
- `IFERROR` to catch and label missing-baseline calculations
- `SUMIF` / `AVERAGEIF` to aggregate population and growth by region
- `LARGE` + `INDEX`/`MATCH` to rank and identify the top 10 most populous and fastest-growing counties
- A dashboard tying it together with KPIs and three charts

## What I found

A few things came out of the analysis that I didn't expect going in:

- **Isiolo (17.9%) and Lamu (16.3%)** are Kenya's fastest-growing counties by this measure between 2019 and 2023 — both relatively small, historically overlooked counties, not the major urban centers I'd have guessed.
- **Rift Valley holds the largest population share nationally**, at roughly 27% — a reflection of how many counties fall within that region rather than any
