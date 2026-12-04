# Rain or Shine: Weather and Traffic Accidents in Cincinnati

ISA 401 Final Project, Fall 2026, Team 24, Section A


## Submission

| Item | Link |
|---|---|
| Dashboard (Tableau Public) | [Tableau Storyboard](https://public.tableau.com/views/cincinnati_time_seasonality/RainorShine) |
| Recorded technical presentation (YouTube, unlisted) | [Technical Presentation](https://youtu.be/kJulthtO_2Q) |
| This repository | [GitHub Repository](https://github.com/ratheei/cincinnati-weather-traffic-crashes) |

## Team

| Member | What I built | Portfolio project entry |
|---|---|---|
| Everett Rathe | Led technical development and contributed to dashboard development and presentation preparation. | [Portfolio Project](https://ratheei.github.io/portfolio/#rain-or-shine) |
| Ty Lundgren | Contributed to exploratory analysis, dashboard development, and interpretation of findings. | [Portfolio Project](https://lundgrenty.github.io/Portfolio/#rain-or-shine) |
| Ethan Vukovic | Contributed to dashboard development, visualization design, and interpretation of findings. | [Portfolio Project](https://ethanvukovic.github.io/portfolio-2/) |

Each member adds this project to their own portfolio site, in their own words, with a link back to this repository and the dashboard, and updates the Skills section of their portfolio and of their `business_intelligence` README with skills they used in this project.

## The Question

How are weather conditions associated with the frequency and severity of traffic accidents in Cincinnati between 2023 and 2025?

Understanding the relationship between weather and traffic accidents can help drivers, transportation officials, and local governments identify conditions associated with higher crash frequency.

Rather than analyzing an existing dataset, we combined traffic crash reports, historical hourly weather observations, and daily sunrise and sunset information.

## Data Sources

| Source | Link | Method | One row is | Code |
|---|---|---|---|---|
| City of Cincinnati Traffic Crash Data | https://data.cincinnati-oh.gov/resource/7iz8-ecuw.json | API | A record associated with a reported traffic crash | `markdowns/01_acquire.Rmd` |
| Open-Meteo Historical Weather API | https://open-meteo.com/en/docs/historical-weather-api | API | One hourly weather observation | `markdowns/01_acquire.Rmd` |
| Time and Date | https://www.timeanddate.com/sun/usa/cincinnati | Web scraping | One calendar day's sunrise, sunset, and daylight information | `markdowns/01_acquire.Rmd` |

## Pipeline

| Step | File | What it does |
|---|---|---|
| 1. Acquire | `markdowns/01_acquire.Rmd` | Retrieves traffic crash and historical weather data through APIs and scrapes 36 monthly sunrise and sunset tables. |
| 2. Clean and transform | `markdowns/02_clean.Rmd` | Examines missing values, removes duplicate crash-level records, standardizes dates and times, handles daylight saving time, and converts variables into usable formats. |
| 3. Merge | `markdowns/03_merge.Rmd` | Joins crash reports with hourly weather and daily sunlight data, creates additional analytical variables, and builds an hourly dataset that includes hours without crashes. |
| 4. Validate and summarize | `markdowns/04_validate.Rmd` | Evaluates ten validation rules and generates descriptive summaries of crash frequency, severity, weather, daylight, and seasonality. |

Raw files go in `data/raw/`; the cleaned and merged files go in `data/processed/`.

## How to Reproduce

1. R version: 4.6.1.
2. Install the required R packages:

   ```r
   install.packages(c("tidyverse", "httr", "jsonlite",
                      "lubridate", "rvest", "rmarkdown", "knitr"))
   ```

3. No API keys are required for the data sources used in this project.
4. Clone this repository and open `project.Rproj` in RStudio.
5. Knit the four files in `markdowns/` in order, 01 to 04.
6. The final datasets and validation results will be saved in `data/processed/`.

## The Final Dataset

### Crash-Level Dataset

- File: `data/processed/crashes_final.csv`
- One row is: One unique traffic crash report.
- Rows: 45,546
- Columns: 37

### Hourly Dataset

- File: `data/processed/hourly_final.csv`
- One row is: One unambiguous local hourly weather observation with associated crash counts.
- Rows: 26,298
- Columns: 22

The crash-level dataset is used to analyze individual crash characteristics and severity. The hourly dataset is used to compare crash frequency across weather conditions, including hours when no crashes occurred.

### Data Dictionary

| Column | Type | Description | Source |
|---|---|---|---|
| reportnumber | Character | Unique crash report identifier | Cincinnati |
| eventdate | Datetime | Recorded local date and time of crash | Cincinnati |
| latitude | Numeric | Latitude of reported crash | Cincinnati |
| longitude | Numeric | Longitude of reported crash | Cincinnati |
| crashlocation | Character | Crash location classification | Cincinnati |
| roadcontour | Character | Road contour classification | Cincinnati |
| roadconditionsprimary | Character | Reported road conditions | Cincinnati |
| mannerofcrash | Character | Type of collision | Cincinnati |
| roadsurface | Character | Road surface material | Cincinnati |
| lightconditionsprimary | Character | Reported lighting conditions | Cincinnati |
| address | Character | Reported crash address | Cincinnati |
| snaneighborhood | Character | Cincinnati neighborhood | Cincinnati |
| crashseverity | Character | Reported crash severity | Cincinnati |
| reported_weather | Character | Weather conditions recorded in the crash report | Cincinnati |
| temperature_2m | Numeric | Air temperature in degrees Fahrenheit | Open-Meteo |
| precipitation | Numeric | Precipitation in inches | Open-Meteo |
| rain | Numeric | Rainfall in inches | Open-Meteo |
| snowfall | Numeric | Snowfall in inches | Open-Meteo |
| relative_humidity_2m | Numeric | Relative humidity percentage | Open-Meteo |
| wind_speed_10m | Numeric | Wind speed in miles per hour | Open-Meteo |
| weather_code | Numeric | WMO weather classification code | Open-Meteo |
| sunrise | Time | Local sunrise time | Time and Date |
| sunset | Time | Local sunset time | Time and Date |
| sunrise_minutes | Numeric | Minutes after midnight until sunrise | Derived |
| sunset_minutes | Numeric | Minutes after midnight until sunset | Derived |
| daylight_hours | Numeric | Total hours of daylight on a given date | Time and Date |
| date | Date | Calendar date | Derived |
| hour | Numeric | Hour of day, from 0 to 23 | Derived |
| month | Numeric | Month of year | Derived |
| year | Numeric | Calendar year | Derived |
| weekday | Character | Day of week | Derived |
| hour_key | Datetime | Local clock-hour join key | Derived |
| crash_minutes | Numeric | Minutes after midnight when a crash occurred | Derived |
| season | Character | Winter, spring, summer, or fall | Derived |
| daylight_status | Character | Before sunrise, daylight, or after sunset | Derived |
| injury_crash | Character | Property damage only or injury/possible injury | Derived |
| weather_category | Character | Dry, rain, snow, mixed precipitation, or other precipitation | Derived |
| crash_count | Numeric | Number of crash reports during an hour | Derived |
| injury_crash_count | Numeric | Number of injury or possible injury crashes during an hour | Derived |

## Data Issues and How We Handled Them

### Duplicate Crash Records

The original traffic crash dataset contained 94,704 records, including 3,220 exact duplicate rows. Multiple records were also associated with the same crash report number because the original dataset included vehicle- and person-level information.

We verified that the selected crash-level variables were consistent across records sharing a report number. We then retained the relevant crash-level variables and removed duplicate records, resulting in 45,546 unique crash reports.

### Missing Values

The original crash dataset contained missing values in several person- and vehicle-level variables. These variables were not required for our research question and were excluded from the final dataset.

### Inconsistent Date and Time Formats

The three data sources used different date and time formats. We standardized these formats and created a common hourly key for merging crash and weather observations, along with a calendar date for merging sunrise and sunset information.

### Daylight Saving Time

Historical weather timestamps were retrieved in UTC and converted to Cincinnati local clock time. Repeated clock hours during the fall daylight saving time transitions were excluded from the hourly dataset because the corresponding crash timestamps could not reliably distinguish between the two occurrences of the same hour.

Spring daylight saving time transitions also contain nonexistent local clock hours.

### Unmatched Weather Observations

Fifteen crash reports could not be matched to an unambiguous hourly weather observation. These reports were retained in the crash-level dataset but excluded from weather-based comparisons.

All crash reports successfully matched to daily sunrise and sunset information.

### Hours Without Crashes

The hourly dataset retains weather observations even when no crashes were reported. These observations were assigned a crash count of zero. This allows us to calculate average crashes per hour rather than relying only on total crash counts.

## Validation Table

The following validation rules were evaluated in `markdowns/04_validate.Rmd`.

| Rule | Rows that break it | What we did |
|---|---:|---|
| Unique crash report numbers | 0 | Verified report number uniqueness |
| Unique hourly keys | 0 | Removed ambiguous repeated clock hours |
| Dates within study period | 0 | Restricted observations to 2023–2025 |
| Nonnegative crash counts | 0 | Verified hourly crash counts |
| Injury counts do not exceed total crashes | 0 | Compared hourly injury and total crash counts |
| Nonnegative precipitation and wind speed | 0 | Checked weather measurements |
| Humidity between 0 and 100 | 0 | Checked relative humidity values |
| Sunrise before sunset | 0 | Compared daily sunrise and sunset times |
| Complete sunrise and sunset matches | 0 | Verified successful daily joins |
| Crash totals reconcile | 0 | Accounted for the 15 unmatched crash reports |

All ten validation rules passed.

The validation results are saved in `data/processed/validation_results.csv`.

## Limitations

- The analysis identifies associations between weather conditions and traffic accidents but cannot establish causation.
- Traffic volume data was not included. Therefore, crashes per hour measures crash frequency rather than crash probability per driver or vehicle.
- Weather observations represent a central Cincinnati location and may not capture conditions at every individual crash location.
- Precipitation measurements are associated with the preceding hour at the weather observation timestamp.
- Crash timestamps are treated as Cincinnati local clock times.
- Fifteen crash reports were excluded from weather-based comparisons because of daylight saving time ambiguity.
- Some weather categories, particularly mixed rain and snow, contain relatively few hourly observations.
- The analysis relies on reported traffic crashes and does not account for unreported accidents.
- Injury classifications include suspected and possible injuries rather than only confirmed injuries.
