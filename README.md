# NYC 311 Service Complaints — Brooklyn, Q2 2026

## Overview
Analysis of NYC 311 service request complaints filed in Brooklyn between 
April 1 and June 30, 2026, examining which city agencies saw the fastest-rising 
complaint volume over the quarter.

## Key Findings
- DPR (Parks & Recreation) had the highest relative growth rate at ~9.3%/week, despite NYPD having the largest raw 
  increase in absolute complaints.
- HPD (Housing Preservation and Development) had the lowest raw growth slope at -51.65, but OOS (Office of the Sheriff) had the lowest relative growth at -(~3.07%)

## Data Source
https://data.cityofnewyork.us/Social-Services/311-Service-Requests-from-2020-to-Present/erm2-nwe9/data_preview


## Tools Used
- PostgreSQL (data storage, cleaning, weekly aggregation, linear regression via `regr_slope`)
- Python (pandas, matplotlib) for visualization
- pgAdmin

## Methodology
1. Filtered ~303K Brooklyn complaints from the full dataset
2. Loaded into PostgreSQL via a staging table, then cast to proper types
3. Aggregated complaints into weekly counts per agency
4. Computed both raw growth slope and a volume-normalized growth rate per agency
5. **Data quality note:** the final week (starting June 30, a Tuesday) only 
   captured 2 of 7 days, artificially deflating that week's counts across every 
   agency. This was caught by comparing patterns across all agencies simultaneously 
   and excluded from the regression to avoid skewing slope estimates.

## Results
When ranked by raw growth slope, NYPD's rate (315.30) is roughly 2.9x DPR's (109.38). But when growth is normalized as a percentage of each agency's own average volume, the ranking flips — DPR (Parks and Recreation) rises to the top with a ~9.3% weekly growth rate, while NYPD's is only ~2.8%. This makes sense: NYPD receives the highest complaint volume year-round, so even a large absolute increase represents a small relative change. DPR receives far fewer complaints overall, but Q2 spans the start of spring — a plausible driver, given parks typically reopen and undergo maintenance in warmer months. This comparison highlights why raw and normalized growth metrics can tell different stories: raw slope favors high-volume agencies, while the normalized rate better isolates which agencies are changing fastest relative to their own baseline.
