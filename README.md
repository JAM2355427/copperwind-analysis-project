# Copperwind Analysis Project
This project analyzes 900 synthetic support tickets from Copperwind IT Services, a fictional company, opened between January 2024 and June 2026, to compare how often after-hours and business-hours tickets receive a satisfaction rating. Initial exploration shows that 65% of after-hours tickets have a rating, compared with 92% of business-hours tickets, while the average ratings are similar (3.83 and 3.80). The goal is to measure this gap, examine what in the ticket data might explain it, and consider what it means for how much the satisfaction scores can tell us about after-hours service.
## Analysis Question
How does the satisfaction rating response rate differ between after-hours and business-hours tickets, and what might explain it?
## Data Sources
Copperwind Tickets: Jorge Vega, accessed December 2026.
(data/raw/copperwind_tickets_full.csv). License: Creative Commons Attribution 4.0 International (CC BY 4.0).
See `data/README.md` for the full data description and its limits.
## How to Run This Project
1. Clone or download this repository.
2. Install the packages: `pip install -r requirements.txt`
3. Open `notebooks/analysis.ipynb` in JupyterLab.
4. Choose **Kernel > Restart Kernel and Run All Cells**.
## Key Findings
* 91.9% of business-hours tickets (582 of 633) have a satisfaction rating, compared with 65.2% of after-hours tickets (174 of 267), a gap of about 27 percentage points.
* The gap shows up in every ticket category and in all 10 quarters from 2024 to 2026, and it is about the same for both teams, so it is not caused by one team, priority level or time period. The median resolution time is 3.1 hours in both groups.
* After-hours customers supply only 23.0% of the ratings but open 29.7% of the tickets, and clients who use after-hours support more answer the survey less (correlation -0.46 across 40 clients), so the overall average rating of 3.81 leans toward business-hours customers.
## Limitations and Future Work
* The data is synthetic and was generated so that satisfaction ratings are missing more often on after-hours tickets. This analysis can demonstrate that response bias, but it cannot reveal a real-world cause for it.
* With more time I would use the clients file (industry, size and contract tier) and the technician roster (capacity and certification) to test whether they explain the gap, and run a statistical test to confirm the differences are not due to chance. With more data I would want records of how and when each survey was sent, plus a measure of the full time customers wait, since `resolution_hours` appears to count working time only.
## Project Structure
```
portfolio-project/
├── data/
│ ├── raw/ # Original data, never edited
│ └── README.md # Data sources and limits
├── notebooks/
│ └── analysis.ipynb # The full analysis
├── output/
│ └── figures/ # Saved charts
├── requirements.txt
└── README.md
```
## Author
James Hutchison, December 2026. Built for CIS215 Foundations of Data
Analytics at Phoenix College.

## AI Usage Disclosure
I used Claude Sonnet 5.5 and Claude Opus 5.5 on my Claude Pro account to assist in the completion of this project.
