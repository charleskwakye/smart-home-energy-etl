# Energy Consumption ETL Pipeline

A data engineering project that processes household electricity consumption data using Databricks.

## What This Project Does

This project takes raw electricity usage data from a smart meter system and processes it through three stages:
1. **Bronze**: Store raw data as-is
2. **Silver**: Clean and organize the data
3. **Gold**: Create summary tables for analysis

The goal is to help an energy analytics team understand when and how electricity is being used in a household.

## The Data

**Source**: UCI Machine Learning Repository - Individual Household Electric Power Consumption  
**Size**: Over 2 million rows of minute-by-minute data  
**Download**: https://archive.ics.uci.edu/ml/machine-learning-databases/00235/household_power_consumption.zip

The dataset tracks:
- Date and time of measurements
- Total power being used (global active power)
- Voltage and current levels
- Three sub-meters tracking different areas of the house:
  - Sub-meter 1: Kitchen appliances
  - Sub-meter 2: Laundry room
  - Sub-meter 3: Water heater and air conditioner

## How the Pipeline Works

### Architecture Diagram

![Pipeline Architecture](docs/internship_architecture.drawio.svg)

The diagram shows how data flows from the raw source through three layers: Bronze (raw), Silver (cleaned), and Gold (summary tables).

### Environment Setup

**File**: `config/setup.ipynb`

This notebook initializes the ETL infrastructure and must be run first.

**Infrastructure Setup:**
- Creates catalog: `energy_demand_catalog`
- Creates schema based on selected environment (dev or prod)
- Creates volume for file storage

**Variables Defined:**
- Table names and full paths for all layers (bronze, silver, gold)
- Storage paths for data and checkpoints
- Source data URL

**Environment Selection:**
- Use the dropdown widget to toggle between dev and prod environments

### Bronze Layer

**File**: `notebooks/01_bronze.ipynb`

This layer downloads the raw data file and stores it without changes.

What it does:
- Downloads ZIP file from the UCI website
- Extracts the text file
- Reads it with semicolon separators
- Adds two metadata columns:
  - `_ingestion_timestamp`: When the data was loaded
  - `_source_file_name`: Where the file came from
- Saves as a Delta table

Output table: `energy_demand_catalog.{env}.raw_power_usage`

### Silver Layer

**File**: `notebooks/02_silver.ipynb`

This layer cleans and prepares the data for analysis.

Cleaning steps:
- Combines Date and Time columns into one datetime column
- Converts numbers from text to decimal format
- Replaces missing values (shown as "?") with empty values
- Removes rows with bad timestamps
- Filters out negative power readings
- Renames all columns to use lowercase with underscores

**Sub-meter Unit Conversion:**
- Sub-meter values were converted from Wh to kWh (divided by 1000)
- This was necessary because Power BI calculations revealed the original readings were in Wh, not kWh
- Sub-meter readings represent only a portion of household consumption (some appliances are unmetered)
- Unmetered consumption is calculated in Power BI using DAX
- The original column names were preserved to avoid schema mismatch with the expected project structure

New columns added:
- `hour_of_day`: Hour number (0-23)
- `day_of_week`: Day name (Monday, Tuesday, etc.)
- `is_weekend`: True if Saturday or Sunday
- `consumption_kwh`: Energy used in kilowatt-hours

Output table: `energy_demand_catalog.{env}.silver_power_consumption`

Also exports cleaned data as a CSV file.

### Gold Layer

**File**: `notebooks/03_gold.ipynb`

This layer creates three summary tables for business analysis.

#### Table 1: Hourly Summary
**Name**: `agg_hourly_metrics`

Shows average usage patterns by hour of day:
- hour_of_day
- avg_consumption_kwh
- min_voltage
- max_voltage
- avg_current_intensity

Purpose: Find which hours of the day use the most electricity.

#### Table 2: Daily Summary
**Name**: `agg_daily_metrics`

Shows daily totals and patterns:
- date
- total_kwh (total energy used that day)
- avg_kwh (average per measurement)
- peak_hour (which hour had the highest usage)
- weekend_flag (1 if weekend, 0 if weekday)

Purpose: Compare weekdays to weekends and track daily trends.

#### Table 3: Sub-Meter Summary
**Name**: `agg_submeter_metrics`

Shows daily totals by area of the house:
- date
- sub_meter_1_total (kitchen)
- sub_meter_2_total (laundry)
- sub_meter_3_total (water heater and AC)

Purpose: See which parts of the house use the most energy.

## Project Files

```
energy-demand-etl/
├── config/
│   └── setup.ipynb              # Setup code
├── notebooks/
│   ├── 01_bronze.ipynb          # Bronze layer
│   ├── 02_silver.ipynb          # Silver layer  
│   └── 03_gold.ipynb            # Gold layer
├── docs/
│   └── internship_architecture.drawio.svg  # Diagram
└── README.md                    # This file
```

## What You Get

After running all notebooks, you will have:

1. **Four Delta tables** in Databricks:
   - raw_power_usage (bronze)
   - silver_power_consumption (silver)
   - agg_hourly_metrics (gold)
   - agg_daily_metrics (gold)
   - agg_submeter_metrics (gold)

2. **Cleaned data CSV** exported to your volume storage

3. **Sample outputs** displayed in the Gold notebook

## Key Findings

The Gold tables help answer questions like:

- What time of day uses the most electricity?
- Do weekends use more or less power than weekdays?
- Which uses more energy: the kitchen, laundry, or water heater?
- What was the highest usage day?

Example insights:
- Evening hours (6 PM to 9 PM) usually have peak usage
- Water heater and AC (sub-meter 3) typically account for the most consumption
- Weekends may show different patterns than weekdays

## Technical Details

**Platform**: Databricks  
**Language**: Python with PySpark  
**Storage**: Delta Lake tables  
**Architecture**: Medallion (Bronze-Silver-Gold)

## Requirements Met

This project fulfills all internship requirements:

- Bronze layer with raw data and metadata columns
- Silver layer with data cleaning and new features
- Gold layer with three analytical tables
- All tables include display() for viewing results
- Architecture diagram included
- Cleaned data exported as CSV
- Well-commented code throughout

## Data Visualization Dashboards

### Microsoft Fabric & Power BI Analytics

After processing the data in Databricks, I connected directly to my Delta tables through Microsoft Fabric's Lakehouse architecture to build an interactive business intelligence dashboard.

### Data Modeling & DAX

Rather than moving data or building a complex new schema, I leveraged the aggregated tables already created in my Gold layer (`agg_daily_metrics`, `agg_hourly_metrics`, `agg_submeter_metrics`).

- Established a semantic model by building a custom Date Dimension (DIM_DATE) using DAX
- Created relationships bridging DIM_DATE to daily and sub-meter tables for cross-filtering
- Kept `agg_hourly_metrics` disconnected for independent time-of-day analysis

#### Semantic Model Diagram

![Semantic Model](docs/semantic_model_diagram.png)

**Note:** This is not a traditional star or snowflake schema. The model connects directly to Delta tables from the Databricks Lakehouse, with additional DAX measures layered on top for business logic.

**DAX Development Focus:**
A major focus was solving a data quality issue: the dataset's three sub-meters do not track the entire house. I wrote custom DAX to calculate **Unmetered Consumption** (Total Household Energy - Sum of Sub-Meters). Other key measures included:
- Calculating the most common peak hour using statistical mode (SUMMARIZE, MAXX)
- Calculating weekend vs. weekday variances

### The Interactive Dashboard

I designed a 3-page Power BI report to directly answer the business questions posed in the project assignment.

#### Page 1: Executive Overview
![Executive Overview](docs/executive_overview.png)

**What it shows:** Top-level KPIs (Total kWh, Daily Averages), a 4-year daily consumption trend line, and percentage gauges showing the exact share of energy each appliance uses.

**Project Purpose Solved:** Understand day-wise variations & off-peak patterns. The dashboard clearly visualizes seasonal day-to-day shifts and calculates a +17.9% higher consumption variance on weekends compared to weekdays.

#### Page 2: Temporal Patterns
![Temporal Patterns](docs/temporal_patterns.png)

**What it shows:** Hourly bar charts showing the daily consumption curve, current intensity, voltage stability, and a table isolating the Top 10 Highest Consumption Days.

**Project Purpose Solved:** Identify peak load hours. The visuals explicitly identify 20:00 (8:00 PM) as the household's absolute peak load hour, with evening usage running up to 3x higher than early morning baseline hours.

#### Page 3: Appliance Breakdown
![Appliance Breakdown](docs/appliance_breakdown.png)

**What it shows:** Smooth, aggregated 100% stacked area and column charts proving how the household's energy usage is distributed across specific appliances versus the rest of the house over time.

**Project Purpose Solved:** Analyze kitchen, laundry, and water heating consumption. The dashboard reveals that while the Water Heater/AC is the largest tracked appliance (35.5%), over 50% of the home's total energy is actually unmetered (lights, standard wall outlets, untracked electronics), highlighting a massive gap in the physical sub-metering setup.

### Key Business Insights

- **The 8 PM Spike:** Energy usage follows a steep "duck curve," peaking consistently at 8 PM.
- **Weekend Surge:** The household distinctively uses more electricity on weekends (+17.9%).
- **The Unmetered Gap:** Over half of the household's energy footprint is invisible to the current sub-meters, proving a strong business case for installing additional tracking for lighting and general electronics.
- **Seasonality:** Time-series tracking shows clear winter consumption peaks, directly tying energy spikes to cold-weather heating demands.

## Future Extensions

- Demand forecasting models

## Notes

- The pipeline runs in batch mode (not streaming)
- Data is downloaded once and reused in dev mode
- All column names use snake_case format

---

Created for Data Engineering Internship
