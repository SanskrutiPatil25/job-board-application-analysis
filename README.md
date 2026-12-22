# Student Job Board Application Analysis

Three months (July to September 2026) of synthetic job applications, analysed to answer three manager questions.

**Start here:** `manager_summary.pdf` (note and chart), then `job_board_analysis.ipynb` (all work, with outputs).

## Dataset
`job-board-applications.csv` is the made-up file supplied with the task: one row per application, 1,206 rows, 11 columns. It contains no real personal data. It is never overwritten.

## Questions and findings
| Question | Finding |
|---|---|
| Hires per 100 applications by source | Referral 10.7, email 8.1, search 5.7, college 3.4, social 2.3. The leader changes by role category and hire counts are small. |
| Shortlisting with all 4 steps | 48.4% vs 9.3%, a 39.1 point gap (association, not proof of cause). |
| Paid vs unpaid replies | Median 3 vs 7 days; no reply yet 13.1% vs 29.6%. |

## Cleaning decisions
- Removed 6 exact duplicate rows (1,206 to 1,200).
- Standardised 9 inconsistent `work_mode` labels.
- Labelled 15 missing sources `Unknown`: kept in totals and the other two questions, left out of the source ranking.
- Kept blank reply days blank (no reply yet).
- Dates, stipends, step counts, yes/no values and outcome order passed all checks.

## Tools
Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter.

## How to run
Python 3.12 or newer:

    pip install -r requirements.txt
    jupyter nbconvert --to notebook --execute --inplace job_board_analysis.ipynb

Or open the notebook in Google Colab, upload `job-board-applications.csv` to the session, and choose Runtime > Run all.

The notebook recreates `cleaned_applications.csv` and the three charts, and its last cell checks the headline numbers. `manager_summary.pdf` is a written note and is not regenerated. Bootstrap ranges use a fixed random seed.

## Use of AI tools
**AI Assistance:** Claude AI helped generate the initial code, charts, README and manager summary.

**My Contribution:** I reviewed the code and data-cleaning process, ran the notebook in Google Colab, verified the results, checked the charts and prepared the final project for submission.
