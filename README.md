# Account Takeover Risk Scoring

This project demonstrates an explainable approach to identifying potential account takeover (ATO)
login events using Python and pandas in a Jupyter Notebook.

Account takeover (ATO) is a type of fraud in which an attacker gains unauthorized access
to user accounts by guessing passwords, using stolen credentials, or exploiting weaknesses
in authentication.

## Project Overview

- Created a small synthetic dataset simulating login events.
- Built fraud signals including:
  - login hour (off-hours risk)
  - IP reputation (IP risk score)
  - device reuse across accounts
  - repeated failed login attempts
- Combined these signals into a weighted risk score.
- Sorted events to prioritize high-risk login events for manual review.

## Key Skills Demonstrated

- Python programming
- pandas for data manipulation
- feature engineering for fraud signals
- explainable risk scoring logic
- Jupyter Notebook documentation

## Tools Used

- Python
- pandas
- Jupyter Notebook
