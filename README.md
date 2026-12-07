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
* [Finding 1, with a number in it.]
* [Finding 2, with a number in it.]
* [Finding 3, with a number in it.]
## Limitations and Future Work
* The data is synthetic and was generated so that satisfaction ratings are missing more often on after-hours tickets. This analysis can demonstrate that response bias, but it cannot reveal a real-world cause for it.
* [What you would do next with more time or more data.]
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
