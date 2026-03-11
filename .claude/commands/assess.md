---
name: fm-triage:assess
description: Assess work order data quality from a CMMS export. Paste or provide a CSV/Excel export of work orders. Returns data completeness score, pattern analysis, and automation opportunities.
---

# Work Order Assessment

Analyze CMMS work order data using the `work-order-assessment` skill.

## Usage

```
/assess <file path>              # Assess work orders from a file (CSV, Excel)
/assess                          # Assess from pasted data
/assess sample                   # Run assessment on sample data to see the output format
```

## Instructions

1. Read the `work-order-assessment` skill for the full assessment methodology
2. Parse the provided work order data (CSV, tab-separated, or freeform)
3. Apply all 7 assessment dimensions from the skill
4. Output the full assessment report in the format specified
5. Highlight the top 3 automation opportunities with estimated savings

## Sample Data

If the user runs `/assess sample`, use this sample dataset to demonstrate the output:

```csv
id,date,description,category,priority,assigned_to,location,status,completed_date,cost
WO-001,2026-01-15,AC not cooling in suite 200,HVAC,High,Bob Smith,Bldg A Suite 200,Completed,2026-01-16,450
WO-002,2026-01-15,Light out in parking garage B,Other,Normal,,Parking B,Open,,
WO-003,2026-01-16,Water leak in men's restroom 2nd floor,Plumbing,Urgent,Mike Johnson,Bldg A Floor 2,Completed,2026-01-16,325
WO-004,2026-01-17,Tenant complaint about temperature,HVAC,Normal,,Bldg A Suite 200,Open,,
WO-005,2026-01-18,Elevator making noise,Other,Normal,Bob Smith,Bldg A,Completed,2026-01-22,0
WO-006,2026-01-20,AC not working suite 200,A/C,High,Bob Smith,Suite 200,Completed,2026-01-21,550
WO-007,2026-01-22,Badge reader broken at main entrance,Security,Urgent,Security Team,Main Entrance,Completed,2026-01-23,275
WO-008,2026-01-25,Paint touch-up lobby,General,Low,,Lobby,Open,,
WO-009,2026-01-28,AC unit leaking water suite 200,HVAC,High,Bob Smith,Bldg A Suite 200,Completed,2026-01-29,680
WO-010,2026-02-01,Pest control - ant issue break room,Other,Normal,,Break Room,Open,,
```

This sample intentionally contains common issues: inconsistent categories (HVAC vs A/C), missing assignments, a repeat issue pattern (Suite 200 HVAC), missing costs, and a safety item (parking lighting) marked as normal priority.
