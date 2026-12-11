# Cyclistic Bike-Share Analysis

An exploratory data analysis of Cyclistic's Chicago bike-sharing service, investigating differences in usage patterns between annual members and casual riders.

**Google Data Analytics Professional Certificate — Capstone Project**

**Tools:** R · Tidyverse · dplyr · ggplot2 · lubridate

## Project Overview

Cyclistic offers bike-sharing services to two customer groups: annual members and casual riders.

The objective of this analysis is to understand how these groups use the service differently and identify behavioural patterns that could help inform strategies for converting casual riders into annual members.

The analysis uses 12 months of historical trip data, covering **June 2021 to May 2022**.

## Business Questions

- How does ride frequency differ between annual members and casual riders?
- How does average ride duration compare between the two groups?
- How does usage vary by month and day of the week?
- Do members and casual riders prefer different bike types?
- Which starting stations, ending stations, and routes are most frequently used?
- What behavioural differences could inform membership-conversion strategies?

## Analytical Approach

### Data Preparation

- Imported and combined 12 monthly trip datasets.
- Compared column names and data types across the source datasets.
- Created date-related fields for monthly and weekday analysis.
- Calculated ride duration from trip start and end timestamps.
- Removed records containing missing values and trips with non-positive durations.
- Prepared station and route information for further analysis.

### Exploratory Data Analysis

Compared member and casual rider behaviour across:

- Total ride volume and average ride duration.
- Monthly usage patterns and seasonality.
- Weekday ride frequency and duration.
- Bike-type preferences.
- Popular starting and ending stations.
- Frequently travelled routes.

### Visualisation

Used `ggplot2` to communicate differences in rider behaviour through comparative charts and dashboards.

## Technologies

| Technology | Application                           |
| ---------- | ------------------------------------- |
| R          | Data analysis                         |
| RStudio    | Development environment               |
| Tidyverse  | Data manipulation                     |
| dplyr      | Filtering, grouping and summarisation |
| ggplot2    | Data visualisation                    |
| lubridate  | Date and time operations              |
| janitor    | Dataset comparison                    |
| skimr      | Data exploration                      |

## Repository Contents

| File                                         | Description                  |
| -------------------------------------------- | ---------------------------- |
| `Cyclistic Bike Sharing Data Analysis.rmd`   | R Markdown source code       |
| `Cyclistic Bike Sharing Data Analysis.pdf`   | Rendered analysis report     |
| `Cyclistic-Bike-Sharing-Data-Analysis.pdf`   | Additional analysis report   |
| `Case-Study-1-PDF.pdf`                       | Capstone case study          |
| `Dashboard 1.png`                            | Data visualisation dashboard |
| `Dashboard 2.png`                            | Data visualisation dashboard |
| `Cyclistic Bike Sharing Data Analysis.Rproj` | RStudio project file         |

## Running the Analysis

1. Clone this repository.
2. Download the 12 monthly trip datasets covering June 2021 through May 2022 from the [Divvy System Data portal](https://divvybikes.com/system-data).
3. Place the CSV files in the project working directory.
4. Open `Cyclistic Bike Sharing Data Analysis.Rproj` in RStudio.
5. Install the required packages:

```r
install.packages(c(
  "tidyverse",
  "lubridate",
  "janitor",
  "skimr"
))
```

6. Open `Cyclistic Bike Sharing Data Analysis.rmd` and run the analysis.

## Outcome

The project applies data cleaning, exploratory analysis, aggregation, and visualisation to investigate customer behaviour in a bike-sharing service.

It demonstrates how historical usage data can be transformed into insights that support business understanding and customer-segmentation decisions.

---

**Author:** Devroop Banerjee

**Repository:** [Cyclistic Bike-Share Analysis](https://github.com/devroopb/Google-Data-Analytics-Capstone-Project---Cyclistic-Bike-Sharing)
