# Data Dictionary — Residential PM Dashboard

All values are demo/anonymised. Units and field descriptions below.

## KPI Summary Bar

| Field | Unit | Description |
|---|---|---|
| Project Progress | % | Overall construction completion estimate |
| Budget Committed | % | Proportion of forecast budget committed to date |
| Forecast Final Cost | NZD incl. GST | Total estimated project cost at completion |
| Paid to Date | NZD incl. GST | Cumulative payments made to contractors and suppliers |
| Unpaid Amount | NZD incl. GST | Outstanding invoices approved but not yet paid |
| Budget Variance | NZD incl. GST | Difference between original budget estimate and current forecast (▲ = over) |

## Project Period Tracking

| Field | Description |
|---|---|
| Start Date | Contract or site possession start date |
| PC Date | Practical Completion target date |
| Key Deadline | Final contractual or regulatory deadline |
| Elapsed Days / Weeks | Days/weeks since project start |
| Remaining Days / Weeks | Days/weeks to PC date or key deadline |

## Construction Programme (Gantt)

| Field | Description |
|---|---|
| Stage Code | Programme stage identifier (P00–P90) |
| Stage Name | Construction stage label |
| Planned Bar | Scheduled start–end period (lighter bar) |
| Actual Bar | Confirmed actual progress to date (solid bar) |
| At Risk indicator | Dashed red bar — stage delayed or at risk |
| Today marker | Orange dashed vertical line at current date |

## Facility Status (Budget Donut)

| Segment | Description |
|---|---|
| Paid to Date | Cumulative certified and paid amount |
| Unpaid | Approved but unpaid invoices |
| Variance | Budget overrun amount (if any) |
| Remaining | Forecast remaining spend to completion |

## Site Photo Panel

| Field | Description |
|---|---|
| Date | Date photo was taken |
| Week reference | Construction week (CW = contract week, W = calendar ISO week) |
| Description | Brief site activity note |
| Photographer | Role of person who took the photo |

## Attention Required

| Field | Description |
|---|---|
| Payee label | Anonymised contractor or supplier label |
| Due date | Payment due date |
| Amount | Invoice amount incl. GST |

## Upcoming Milestones

| Field | Description |
|---|---|
| CW / W reference | Contract week and ISO calendar week |
| Date | Milestone target date |
| Description | Milestone event (inspection, survey, consent, etc.) |
| Days remaining | Calendar days from today to milestone |
