# Ticket Fulfillment Analysis

## Overview
This project analyzes a synthetic dataset of 500 support tickets to find patterns in resolution times, common issue types, and ticket distribution by state. It includes charts and a professional-style root cause report in PDF format.

## Features
- Calculates average ticket resolution time
- Finds the most common issue types
- Identifies states with the most issues
- Creates bar and line chart visualizations
- Generates a PDF root cause report with recommendations

## Tech Stack
- Python (Pandas, NumPy, Matplotlib)
- FPDF for PDF generation

## Files
- `support_tickets.csv` – dataset
- `analysis_code.ipynb` – Python analysis code
- `ticket_root_cause_report.pdf` – final report

## View Report
[Click here to view the Root Cause Report (PDF)](ticket_root_cause_report.pdf)

## How to Run
1. Clone this repo:
   ```bash
   git clone https://github.com/yourusername/ticket-fulfillment-analysis.git
   cd ticket-fulfillment-analysis

2. Install dependencies:
   pip install pandas numpy matplotlib fpdf

3. Open and run analysis_code.ipynb in Jupyter      Notebook or Google Colab.