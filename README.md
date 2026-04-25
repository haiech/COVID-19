# COVID-19 Data Repository

This repository contains COVID-19 pandemic data collected and aggregated from multiple sources, including the Center for Systems Science and Engineering (CSSE) at Johns Hopkins University and the World Health Organization (WHO).

## Overview

This is a comprehensive COVID-19 data repository that tracks confirmed cases, deaths, and recoveries worldwide. The data is organized in multiple formats to support various analytical needs, from daily snapshots to time-series analysis.

## Repository Structure

```
COVID-19/
├── csse_covid_19_data/          # CSSE COVID-19 Data
│   ├── csse_covid_19_daily_reports/     # Daily case reports
│   └── csse_covid_19_time_series/       # Time series data
├── data/                        # Processed/aggregated data
├── archived_data/               # Historical archived data
├── override/                    # Data corrections and overrides
└── who_covid_19_situation_reports/      # WHO situation reports
    ├── who_covid_19_sit_rep_pdfs/       # PDF reports
    └── who_covid_19_sit_rep_time_series/ # WHO time series data
```

## Data Sources

### CSSE COVID-19 Data

The `csse_covid_19_data` directory contains data from Johns Hopkins University CSSE, which is widely used for tracking the COVID-19 pandemic globally.

#### Daily Reports (`csse_covid_19_daily_reports/`)

Daily snapshots of COVID-19 cases, organized by date (format: MM-DD-YYYY.csv). Each file contains:
- **FIPS**: Federal Information Processing Standards code (US only)
- **Admin2**: County name (US only)
- **Province_State**: Province, state, or dependency name
- **Country_Region**: Country, region, or sovereignty name
- **Last_Update**: Last update timestamp (UTC)
- **Lat**: Latitude
- **Long_**: Longitude
- **Confirmed**: Cumulative confirmed cases
- **Deaths**: Cumulative deaths
- **Recovered**: Cumulative recovered cases
- **Active**: Active cases (Confirmed - Deaths - Recovered)
- **Combined_Key**: Combination of geographic identifiers

**Date Range**: March 2, 2020 - March 28, 2020 (27 daily reports)

#### Time Series Data (`csse_covid_19_time_series/`)

Three time series files tracking cumulative counts over time:
- `time_series_covid19_confirmed_global.csv` - Confirmed cases globally
- `time_series_covid19_deaths_global.csv` - Deaths globally
- `time_series_covid19_recovered_global.csv` - Recoveries globally

**Format**: Each row represents a geographic location with columns for Province/State, Country/Region, Lat, Long, and daily cumulative counts starting from January 22, 2020.

### Processed Data (`data/`)

Pre-processed and aggregated data files for easier analysis:
- `cases.csv` - Detailed case data at the most granular level
- `cases_country.csv` - Country-level aggregated cases
- `cases_state.csv` - State/province-level aggregated cases (US)
- `cases_time.csv` - Time series formatted case data
- `notFound.csv` - Records of data not found or unavailable

### WHO Situation Reports (`who_covid_19_situation_reports/`)

Official World Health Organization COVID-19 situation reports:
- **who_covid_19_sit_rep_pdfs/**: Original PDF situation reports
- **who_covid_19_sit_rep_time_series/**: Extracted time series data from WHO reports

### Override Data (`override/`)

Contains corrections and overrides for data inconsistencies:
- `override.csv` - Mapping of old/incorrect location names to corrected values

**Fields**:
- old_county, old_province_state, old_country_region: Original values
- County, Province_State, Country_Region: Corrected values
- Lat, Long_: Coordinates
- Confirmed, Deaths, Recovered, Active: Case counts
- FIPS: Location code

### Archived Data (`archived_data/`)

Historical data that has been superseded by newer formats or corrections:
- `archived_time_series/` - Older time series data
- `data/` - Previously processed data files
- `notFound.csv` - Historical records of missing data

## Data Usage

### Loading Daily Reports

Daily reports can be loaded individually by date:

```python
import pandas as pd

# Load a specific date
df = pd.read_csv('csse_covid_19_data/csse_covid_19_daily_reports/03-28-2020.csv')
```

### Loading Time Series Data

Time series data is suitable for trend analysis:

```python
import pandas as pd

# Load confirmed cases time series
confirmed = pd.read_csv('csse_covid_19_data/csse_covid_19_time_series/time_series_covid19_confirmed_global.csv')

# Load deaths time series
deaths = pd.read_csv('csse_covid_19_data/csse_covid_19_time_series/time_series_covid19_deaths_global.csv')

# Load recoveries time series
recovered = pd.read_csv('csse_covid_19_data/csse_covid_19_time_series/time_series_covid19_recovered_global.csv')
```

### Loading Aggregated Data

Pre-processed data for quick analysis:

```python
import pandas as pd

# Country-level summary
countries = pd.read_csv('data/cases_country.csv')

# All cases with full detail
all_cases = pd.read_csv('data/cases.csv')
```

## Data Updates

The data in this repository appears to be from the early stages of the COVID-19 pandemic (January 2020 - March 2020). The repository structure suggests it was designed to receive automated updates.

## Important Notes

1. **Data Quality**: All data should be validated before use. Check the `override/` directory for known corrections.

2. **Timestamps**: The `Last_Update` field uses UTC time. Convert to your local timezone as needed.

3. **Cumulative vs. Daily**:
   - Time series data contains cumulative counts
   - To get daily new cases, calculate the difference between consecutive days

4. **Geographic Granularity**:
   - US data includes county-level detail (Admin2, FIPS)
   - International data is typically at country or province/state level

5. **Missing Data**: Some fields may be empty or zero, particularly:
   - Recovery data (not reported by all regions)
   - Active cases (calculated field, depends on recovery data)

## Data Field Definitions

For detailed field definitions and data dictionary, see [DATA_DICTIONARY.md](DATA_DICTIONARY.md).

## License

Please refer to the original data sources for licensing information:
- Johns Hopkins University CSSE: https://github.com/CSSEGISandData/COVID-19
- World Health Organization: https://www.who.int/

## Contributing

When contributing data corrections, please add entries to the `override/override.csv` file with proper documentation.

## Support

For questions about the data structure or issues with data quality, please check:
1. The override file for known corrections
2. The archived_data directory for historical context
3. Original source repositories for the most up-to-date information

## Acknowledgments

- Johns Hopkins University Center for Systems Science and Engineering (CSSE)
- World Health Organization (WHO)
- All public health organizations worldwide contributing to COVID-19 data collection
