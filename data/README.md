## copperwind_tickets_full.csv

Copperwind's complete ticket history, the dataset behind Try It
Yourself 12.2 and the Copperwind option in Skills Lab 12A. Engineered
and verified by the generator: satisfaction is missing on roughly 35
percent of after-hours tickets but only about 8 percent of
business-hours tickets. The survey silence is not random, which is
the bias lesson in Section 12.1. 900 rows, 11 columns.

| Column | Type | Description |
|--------|------|-------------|
| ticket_id | text | Ticket identifier (T-10001 to T-10900) |
| opened_date | date | Date opened, 2024-01 through 2026-06 |
| closed_date | date | Date closed |
| category | text | Hardware, Software, Network, Security, or Accounts |
| priority | text | Low, Medium, High, or Critical |
| team | text | Deskside or Network Ops |
| technician | text | Assigned technician |
| client_id | text | Joins to copperwind_clients.json |
| resolution_hours | float | Hours from open to close |
| satisfaction | float | Survey score 1-5, missing by a biased pattern |
| after_hours | boolean | Opened outside business hours |

## copperwind_clients.json

The 40 Copperwind client records (same file as Chapter 11), shipped
here so the capstone option stands alone. See the Chapter 11 README
for the field dictionary.

## copperwind_technicians.csv

The 8-row technician roster (same file as Chapter 8), shipped here
for the capstone option. See the Chapter 8 README for the column
dictionary.

**Load from the data pack root:**

```python
df_tickets = pd.read_csv(
    'data/raw/copperwind_tickets_full.csv'
)
```

**Source:** Seeded synthetic data generated for this textbook (base
seed 215, byte-identical on rerun). Copperwind IT Services is a
fictional company created for this textbook. All names, clients, and
records are synthetic. Any resemblance to a real company or person is
coincidental. Accessed December 2026.

## Ethics

All names, clients and records are synthetic, so no real person's information
is used. Results grouped by technician or client should not be read as
judgments about real people or businesses. Because satisfaction ratings are
missing more often for after-hours tickets, the scores should not be used on
their own to judge service quality or staff performance.

## Consent

Because the records are synthetic, no real person was surveyed or asked for
consent. With real ticket data, clients and technicians should be told how
ticket records and survey answers are used, and answering the survey should
stay optional.
