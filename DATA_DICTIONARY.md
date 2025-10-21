# COVID-19 Data Dictionary

This document provides detailed definitions and descriptions for all data fields used across the COVID-19 data repository.

## Table of Contents

1. [Daily Reports Fields](#daily-reports-fields)
2. [Time Series Fields](#time-series-fields)
3. [Processed Data Fields](#processed-data-fields)
4. [Override Data Fields](#override-data-fields)
5. [Data Types and Formats](#data-types-and-formats)
6. [Common Issues and Solutions](#common-issues-and-solutions)

---

## Daily Reports Fields

Fields found in `csse_covid_19_data/csse_covid_19_daily_reports/*.csv`

| Field Name | Data Type | Description | Example | Notes |
|------------|-----------|-------------|---------|-------|
| **FIPS** | Integer | Federal Information Processing Standards code | 45001 | US counties only; 5-digit code for geographic identification |
| **Admin2** | String | County name | Abbeville | US only; second-level administrative division |
| **Province_State** | String | Province, state, or dependency name | South Carolina | May be empty for country-level data |
| **Country_Region** | String | Country, region, or sovereignty name | US | Primary geographic identifier |
| **Last_Update** | DateTime | MM/DD/YYYY HH:MM:SS (24-hour format, UTC) | 2020-03-28 23:05:37 | Time of last data update |
| **Lat** | Float | Latitude coordinate | 34.22333378 | Decimal degrees format |
| **Long_** | Float | Longitude coordinate | -82.46170658 | Decimal degrees format; note underscore suffix |
| **Confirmed** | Integer | Cumulative confirmed cases | 3 | Total confirmed cases to date |
| **Deaths** | Integer | Cumulative deaths | 0 | Total deaths to date |
| **Recovered** | Integer | Cumulative recovered cases | 0 | May be 0 or missing if not reported |
| **Active** | Integer | Currently active cases | 0 | Calculated as: Confirmed - Deaths - Recovered |
| **Combined_Key** | String | Concatenated geographic identifier | "Abbeville, South Carolina, US" | Format: Admin2, Province_State, Country_Region |

### Daily Reports Notes

- **FIPS codes** are only available for US locations
- **Admin2** (county) level detail is primarily for US data
- **Recovered** data is not consistently reported across all regions
- **Active** cases may be 0 when recovery data is unavailable
- **Last_Update** times are in UTC and may vary across records in the same file

---

## Time Series Fields

Fields found in `csse_covid_19_data/csse_covid_19_time_series/*.csv`

| Field Name | Data Type | Description | Example | Notes |
|------------|-----------|-------------|---------|-------|
| **Province/State** | String | Province, state, or dependency name | | May be empty for country-level aggregates |
| **Country/Region** | String | Country, region, or sovereignty name | Afghanistan | Primary identifier |
| **Lat** | Float | Latitude coordinate | 33.0 | Decimal degrees |
| **Long** | Float | Longitude coordinate | 65.0 | Decimal degrees; no underscore in time series |
| **Date Columns** | Integer | Cumulative count for specific date | M/D/YY format | One column per date (e.g., 1/22/20, 1/23/20, ...) |

### Time Series File Types

1. **time_series_covid19_confirmed_global.csv**
   - Contains cumulative confirmed case counts
   - Date range: 1/22/20 onwards
   - One row per geographic location

2. **time_series_covid19_deaths_global.csv**
   - Contains cumulative death counts
   - Date range: 1/22/20 onwards
   - One row per geographic location

3. **time_series_covid19_recovered_global.csv**
   - Contains cumulative recovery counts
   - Date range: 1/22/20 onwards
   - May have missing data for regions not reporting recoveries

### Time Series Notes

- Each date column header is in M/D/YY format (e.g., 1/22/20 = January 22, 2020)
- Values are **cumulative**, not daily increments
- To calculate daily new cases: `new_cases = day[n] - day[n-1]`
- Geographic precision varies (some locations aggregated at country level)

---

## Processed Data Fields

Fields found in `data/*.csv` files

### cases.csv / cases_country.csv / cases_state.csv

| Field Name | Data Type | Description | Notes |
|------------|-----------|-------------|-------|
| **FIPS** | Integer | Federal Information Processing Standards code | US only |
| **Admin2** | String | County name | US only; not in cases_country.csv |
| **Province_State** | String | Province or state name | Not in cases_country.csv |
| **Country_Region** | String | Country name | Present in all files |
| **Last_Update** | DateTime | Timestamp of last update | YYYY-MM-DD HH:MM:SS format |
| **Lat** | Float | Latitude | Decimal degrees |
| **Long_** | Float | Longitude | Decimal degrees |
| **Confirmed** | Integer | Cumulative confirmed cases | Total to date |
| **Deaths** | Integer | Cumulative deaths | Total to date |
| **Recovered** | Integer | Cumulative recoveries | May be 0 or missing |
| **Active** | Integer | Active cases | Confirmed - Deaths - Recovered |
| **Combined_Key** | String | Geographic identifier | In cases.csv only |

### cases_time.csv

Similar to cases.csv but organized for time-series analysis with additional temporal indexing.

---

## Override Data Fields

Fields found in `override/override.csv`

| Field Name | Data Type | Description | Purpose |
|------------|-----------|-------------|---------|
| **old_county** | String | Original county name | For correction tracking |
| **old_province_state** | String | Original province/state name | For correction tracking |
| **old_country_region** | String | Original country name | For correction tracking |
| **County** | String | Corrected county name | New value to use |
| **Province_State** | String | Corrected province/state name | New value to use |
| **Country_Region** | String | Corrected country name | New value to use |
| **Lat** | Float | Corrected latitude | Updated coordinates |
| **Long_** | Float | Corrected longitude | Updated coordinates |
| **Confirmed** | Integer | Override confirmed count | If different from source |
| **Deaths** | Integer | Override death count | If different from source |
| **Recovered** | Integer | Override recovery count | If different from source |
| **Active** | Integer | Override active count | If different from source |
| **FIPS** | Integer | Corrected FIPS code | US locations |

### Override Notes

- Used to correct data quality issues, naming inconsistencies, or geographic errors
- Example: "Belize" corrected, "Myanmar" renamed to "Burma"
- When both old and new values present, prefer the new (non-prefixed) values

---

## Data Types and Formats

### Date and Time Formats

| Context | Format | Example |
|---------|--------|---------|
| Daily report timestamps | YYYY-MM-DD HH:MM:SS | 2020-03-28 23:05:37 |
| Time series column headers | M/D/YY | 1/22/20 |
| Daily report filenames | MM-DD-YYYY.csv | 03-28-2020.csv |

### Numeric Formats

| Field Type | Format | Range | Special Values |
|------------|--------|-------|----------------|
| FIPS | 5-digit integer | 01001-56045 | Empty for non-US |
| Counts (Confirmed/Deaths/Recovered) | Non-negative integer | 0 to N | 0 may indicate no data |
| Coordinates (Lat/Long) | Float | Lat: -90 to 90, Long: -180 to 180 | Standard decimal degrees |

### String Formats

- **Combined_Key**: `"Admin2, Province_State, Country_Region"` (comma-separated, quoted)
- **Location names**: UTF-8 encoded, may contain special characters
- **Empty values**: May appear as empty strings or be omitted entirely

---

## Common Issues and Solutions

### Issue 1: Missing Recovery Data

**Problem**: Many regions do not report recovery data, resulting in zeros or missing values.

**Solution**:
- Use Active cases with caution
- Focus analysis on Confirmed and Deaths which are more consistently reported
- Document assumptions when recovery data is missing

### Issue 2: Inconsistent Geographic Names

**Problem**: Location names may change or have variations (e.g., "Myanmar" vs "Burma").

**Solution**:
- Always check `override/override.csv` for corrections
- Standardize location names before analysis
- Use FIPS codes for US data when possible

### Issue 3: Cumulative vs. Daily Counts

**Problem**: Time series data is cumulative, but daily increments are often needed.

**Solution**:
```python
# Calculate daily new cases
daily_new = df.diff(axis=1)
```

### Issue 4: Timezone Confusion

**Problem**: `Last_Update` timestamps are in UTC but may be compared with local dates.

**Solution**:
- Always convert to consistent timezone
- Document timezone assumptions
- Use date only (not time) for daily aggregations

### Issue 5: Multiple Records per Location

**Problem**: Some locations may have multiple entries due to province/state subdivisions.

**Solution**:
- Aggregate by Country_Region if country-level totals needed
- Use Combined_Key for unique identification
- Check for sub-national divisions in Province_State

---

## Calculation Formulas

### Active Cases
```
Active = Confirmed - Deaths - Recovered
```
**Note**: Only valid when Recovered data is available and accurate.

### Daily New Cases (from Time Series)
```
Daily_New_Cases[date] = Cumulative[date] - Cumulative[date-1]
```

### Case Fatality Rate
```
CFR = (Deaths / Confirmed) * 100
```
**Note**: Should only be calculated with sufficient case counts and complete data.

### Recovery Rate
```
Recovery_Rate = (Recovered / Confirmed) * 100
```
**Note**: Only meaningful when recovery data is reliably reported.

---

## Data Quality Indicators

### High Confidence Fields
- Country_Region
- Confirmed (cases)
- Deaths
- Lat/Long coordinates
- Last_Update timestamp

### Medium Confidence Fields
- Province_State (varies by country)
- FIPS (US only, but reliable)
- Admin2 (US only, generally accurate)

### Lower Confidence Fields
- Recovered (inconsistently reported)
- Active (depends on Recovered accuracy)
- Historical data in archived_data/

---

## Best Practices

1. **Always validate data** before analysis
2. **Check override.csv** for known corrections
3. **Document data sources and dates** used in analysis
4. **Account for missing data** in statistical calculations
5. **Use appropriate aggregation levels** for your analysis
6. **Verify cumulative vs. daily** data interpretation
7. **Standardize location names** before joining datasets
8. **Consider data lag** - Last_Update may vary by location

---

## Revision History

| Date | Version | Changes |
|------|---------|---------|
| 2025-10-21 | 1.0 | Initial data dictionary creation |

---

For questions or clarifications about these data definitions, please refer to:
- Original data sources (Johns Hopkins CSSE, WHO)
- The override.csv file for known data corrections
- Repository issues for community discussion
