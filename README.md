# PMO Project Portfolio & Milestone Tracker (Power BI)

> **Note:** This portfolio project uses a synthetic, self-constructed dataset designed to simulate a realistic enterprise PMO environment.
> 
An interactive 2-page Power BI dashboard designed for PMO, IT Governance, and Controlling stakeholders to monitor project budgets, cost variances, delivery performance, and overdue milestones.

## Dashboard Preview

### Page 1: Portfolio Overview
![Portfolio Overview](dashboard_overview.png)

### Page 2: Milestone Action Tracker (Overdue Exceptions)
![Milestone Action Tracker](action_tracker.png)

## Data Model (Star Schema)
![Data Model](data_model.png)

* **Relational Architecture:** Star schema connecting `Projects` (dimension) and a dedicated `Calendar` table (marked as Date Table) via 1-to-many (`1:*`) relationships to `Milestones` (fact).
* **Measure Organization:** All DAX logic is centralized inside a dedicated `_Measures` table.

## Core DAX Measures

```dax
-- 1. Portfolio Budget
Total Budget = SUM(Projects[Budget_EUR])

-- 2. Cost Variance %
Budget Variance % = 
DIVIDE(
    SUM(Projects[Actual_Spend_EUR]) - [Total Budget],
    [Total Budget],
    0
)

-- 3. Overdue Exception Counter
Delayed Milestones = 
CALCULATE(
    COUNTROWS(Milestones),
    Milestones[Milestone_Status] = "Overdue"
)

-- 4. Delivery Performance (using DAX Variables & FILTER)
On-Time Completion % = 
VAR CompletedTotal = 
    CALCULATE(
        COUNTROWS(Milestones),
        Milestones[Milestone_Status] = "Completed"
    )
VAR CompletedOnTime = 
    CALCULATE(
        COUNTROWS(Milestones),
        FILTER(
            Milestones,
            Milestones[Milestone_Status] = "Completed" &&
            Milestones[Completion_Date] <= Milestones[Due_Date]
        )
    )
RETURN
    DIVIDE(CompletedOnTime, CompletedTotal, 0)
