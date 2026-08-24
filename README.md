# India Groundwater Quality Assessment

This repository contains a compact Excel assessment dashboard built from Indian groundwater monitoring records covering **2012-2021**.

## Files

- `India_Groundwater_Compact_Assessment.xlsx` - the completed workbook.
- `chart_images/` - visual previews of the dashboard charts used in this assessment.

## Workbook Structure

The workbook intentionally uses five sheets so the analysis is easy to follow.

### 1. Raw Data

The original CSV records are combined into one filterable Excel table. This sheet preserves the source values and includes the 2020 Excel source records where valid station rows were available.

### 2. Clean Data

This sheet contains the analysis-ready records after removing rows without a station code, state, year, pH values, or conductivity values. It also contains derived fields:

- `pH Midpoint` - average of pH minimum and maximum.
- `Conductivity Midpoint` - average of conductivity minimum and maximum.
- `Temperature Midpoint` - average of temperature minimum and maximum.
- `pH Status` - Within standard or Outside standard, using the 6.5-8.5 reference range.
- `Conductivity Band` - Low, Moderate, High, or Very high.

### 3. Analysis 1

This sheet contains three separate summary tables and one chart.

- **Table 1: Year coverage** - records, states, average pH, conductivity, and temperature by year.
- **Table 2: State coverage** - record count and average measures by state.
- **Table 3: pH compliance by state** - counts and percentage within the 6.5-8.5 reference range.
- **Chart: Average pH by Year** - shows whether average pH changes over the monitoring period.

### 4. Analysis 2

This sheet contains three different summary tables and one chart.

- **Table 4: Conductivity mix by year** - counts in four conductivity bands for each year.
- **Table 5: Conductivity mix by state** - state-level conductivity risk distribution and very-high share.
- **Table 6: Ten largest monitoring groups** - the ten states with the highest record counts.
- **Chart: Conductivity mix by year** - stacked columns compare the composition of conductivity bands over time.

### 5. Dashboard

The dashboard is the assessment summary page. It contains key measures and four distinct visuals:

- **Average conductivity by state** - compares mean conductivity across states.
- **Overall pH status** - doughnut chart showing the share within or outside the pH reference range.
- **Records by year** - shows monitoring coverage across the years.
- **Very high conductivity share by state** - identifies states with the largest share of very-high readings.

## Chart Visual Previews

### Records by Monitoring Year

![Records by Monitoring Year](chart_images/records_by_year.png)

This chart shows the number of clean monitoring records available for each year.

### Average pH by Year

![Average pH by Year](chart_images/average_ph_by_year.png)

The shaded area marks the 6.5-8.5 reference range used for the pH status classification.

### Highest Average Conductivity by State

![Highest Average Conductivity](chart_images/top_state_conductivity.png)

This view ranks the twelve states with the highest average conductivity midpoint.

### Overall pH Status

![Overall pH Status](chart_images/overall_ph_status.png)

This visual summarizes the proportion of records within and outside the pH reference range.

## Data Quality Note

The workbook contains **8,043 clean records** from **8,312 raw records**. The source repository's earlier line-count estimate was inflated by line breaks inside quoted station names. Rows removed from `Clean Data` were excluded because required analysis fields were missing or invalid.

The summaries are calculated pivot-style tables generated from the clean data. They are separated by analytical question and are not duplicated copies of the same graph.

## Source

Source repository: [India's Ground Water Quality](https://github.com/amandeepdutta13/India-s-Ground-Water-Quality)

Source data covers groundwater monitoring records from India for 2012-2021. The workbook is intended for educational and assessment use.

## Contact

Prepared for the Excel dashboard assessment by Maneeth Rao (`maneeth1302rao@gmail.com`).
