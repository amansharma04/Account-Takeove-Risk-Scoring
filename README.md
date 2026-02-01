# Account-Takeove-Risk-Scoring
Account takeover attacks often involve abnormal login behavior such as risky IP addresses, reused devices, repeated failed login attempts, and off-hours activity. The goal of this project is to prioritize suspicious login events for ATO review.
# Account Takeover Risk Scoring

This project demonstrates an explainable approach to detecting account takeover
attempts using Python and pandas. A synthetic dataset was used to simulate login
behavior and common fraud signals such as IP reputation, device reuse, failed login
attempts, and time-of-day risk.

## Key Skills Demonstrated
- Fraud signal design and feature engineering
- Python and pandas data analysis
- Explainable risk scoring
- Fraud prioritization and decision-making

## Outcome
Login events with multiple overlapping risk indicators were prioritized for manual
review, while low-risk events were filtered out to reduce false positives.
