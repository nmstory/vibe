# Rubric v2 re-rating: the 44 pilot rows

Goal: re-rate the rows that were rated against rubric v1 (archived in `sheet_v1.csv`), this time against [RUBRIC.md](RUBRIC.md) (v2), so human v1 vs v2 and judge-human agreement can be compared on the same rows.

## Rows to rate

Rate these 44 rows of `sheet.csv` and leave the other 61 blank:

- R001 to R040 (40 rows)
- R068, R083, R090, R098 (4 rows)

## Protocol

1. Do **not** open `sheet_v1.csv`, or look at your earlier scores, until all 44 rows are rated.
2. Rate in sheet order, against the v2 anchors and the "Using the scale" guidance in the rubric.
3. Listen with the link if you don't know the track (20-30 seconds is enough). If you still can't judge, leave the cell blank.
4. Rate each row on its own. Some of the 44 are repeats of earlier rows; don't look back for them.
5. Save as **CSV UTF-8**.
6. Note the date and roughly how long it took below.

## Checklist

- [ ] Rated R001-R040
- [ ] Rated R068, R083, R090, R098
- [ ] Committed the filled `sheet.csv`
- [ ] `python -m harness.ratings summary`
- [ ] Compared v1 and v2 human ratings
- [ ] `python -m harness.judge report` for the judge-human agreement
- [ ] Updated the README's rubric v2 section and "Next" list

## Decision rule (set before seeing the results)

If judge-human Spearman rho on `mood_fit` is below about 0.5 on these rows, move to pairwise comparisons. With n=44 the confidence interval is wide, so report it alongside the point estimate.

## Log

- Date rated:
- Time taken:
- Notes (listening conditions, rows you couldn't judge):
