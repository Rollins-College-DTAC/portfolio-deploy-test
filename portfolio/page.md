<!--
  Draft by Claude from Karla's kickoff questionnaire (Nov 13) and CLAUDE.md.
  Karla: rewrite the tagline, "The problem" and "What I learned" in your own words.
-->

## At a glance

| | |
|---|---|
| **My role** | I designed and built it: the data generator, the checks, the database and the dashboard |
| **Built with** | Python, Turso (SQL), TinyDB, Claude, Streamlit, GitHub Actions |
| **Data** | Simulated: a generator invents every team, employee and number, so no real person is in it |
| **Timeline** | November–December 2026, alongside a full-time job |

<div class="metrics">
  <div><strong>TODO</strong><span>supervisor batches processed in the demo run</span></div>
  <div><strong>TODO</strong><span>batches held for a person to review</span></div>
  <div><strong>TODO</strong><span>of 50 hand-labelled records scored correctly</span></div>
</div>

## The problem

For 24 years, the housekeeping supervisors at a resort have tracked each team's production on handwritten sheets, and payroll has been added up by hand. The sheets are hard to read, names get misspelled, and mistakes reach payroll. Preparing payroll takes hours every week.

## What I built

[[pipeline]]

Each day's supervisor entries arrive as a batch. The agent logs the file, stores the entries exactly as they arrived, masks employee names and IDs, then checks and loads them into SQL tables. It compares each team's day with its own last 30 days. Anything unusual is held, and a person reviews and releases it. The agent flags; it never changes a payroll amount on its own.

## Data and database

A typical entry has a team, its employee IDs, a villa type, the number of units cleaned and a date. The data is mixed: the old paper sheets were messy, while the hotel's weekly production report is structured. I expect duplicates, misspelled names, impossible quantities and inconsistent formats, so the agent flags them for review instead of fixing them.

I chose a SQL database (Turso) because employees, teams, villa types, daily production and payroll periods are all connected, and payroll totals must add up exactly.

## Expert models

Routine work runs on rules, SQL and formulas, which are fast, cheap and exact: payroll totals, validation and the z-score. Claude is used only to suggest explanations for unusual discrepancies.

TODO: which expert handled which task in the demo run, and the gold-set score.

## Statistics

I use descriptive statistics with 95% confidence intervals (average production per team per day, and payroll cost per villa) and anomaly detection. A team's day is held when it is far from that team's own normal:

$$z = \frac{x - \bar{x}}{s}$$

A batch is held when the absolute z is above 3 against the team's last 30 days, or when the entries don't reconcile with the hotel's weekly report.

## Governance and safety

- Employee names and IDs are replaced with temporary IDs before any model sees them.
- Supervisors see only data entry and their own team's corrections; the admin view needs a sign-in.
- Approved payroll periods are locked; a change needs a logged reason.
- Text inside a record is treated as data, never as instructions.

## Results

TODO: what the demo run showed, with real numbers and where each came from.

## What I learned

TODO: two or three honest lessons, in your own words. My biggest challenge was finding time alongside full-time work, so I built the essential features first, one stage at a time.

## AI assistance

TODO: copy or summarize the "AI assistance" section you wrote in your README.
