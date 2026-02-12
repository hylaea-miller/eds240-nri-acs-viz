# FEMA National Risk Index & Census Data Visualization

## About

This repository contains data visualization projects analyzing FEMA National Risk Index (NRI) scores and U.S. Census demographic data, with a focus on California counties and climate risk exposure across racial/ethnic groups.

## Purpose

This repository explores two key questions:

1.   **HW2**: How do FEMA National Risk Index scores for counties in California compare to those in other states?

2.   **HW3**: How does climate hazard risk exposure vary across racial/ethnic groups in California?

## Repository Contents

### File Structure

```         
eds240-nri-acs-viz/
│
├── HW2.qmd
├── HW3.qmd
├── data/
│   └── NRI_Table_Counties.csv (gitignored)            
└── README.md                 
```

### Key Files

-   **HW2.qmd**: Visualization comparing California NRI scores to other states
-   **HW3.qmd**: Analysis of climate risk exposure across racial/ethnic groups in California
-   **data/**: Directory containing FEMA NRI county-level data (not tracked in Git)

## Data Access

### Dataset Used

#### FEMA National Risk Index (NRI)

-   **Description**: County-level data on natural hazard risk across the United States
-   **Source**: FEMA Resilience Analysis and Planning Tool (RAPT)
-   **Access**: Download via [RAPT NRI Portal](https://hazards.fema.gov/nri/)

#### American Community Survey (ACS)

-   **Description**: Race and ethnicity population estimates for California counties
-   **Source**: U.S. Census Bureau, 2023
-   **Access**: Retrieved via `tidycensus` package (API key required)

## How to Run the Code

1.  Fork and clone this repository
2.  Download the NRI Counties data from RAPT (see Data Access section)
3.  Place the CSV file in the `data/` directory
4.  Ensure all required R packages are installed
5.  Open and render `HW2.qmd` or `HW3.qmd` in RStudio

## Author

Hylaea Miller

## References & Acknowledgements

### Data Source

-   FEMA. (2025). *National Risk Index* [Data set]. Federal Emergency Management Agency. <https://hazards.fema.gov/nri/>
-   U.S. Census Bureau. (2023). *American Community Survey 1-Year Estimates*. Retrieved via tidycensus R package.

### Course Materials

-   This project was completed as part of EDS 240: Data Visualization & Communication at Bren School of Environmental Science & Management
-   HW2: <https://eds-240-data-viz.github.io/course-materials/assignments/HW2.html>
-   HW3: <https://eds-240-data-viz.github.io/course-materials/assignments/HW3.html>
-   Course instructor: Sam Csik

------------------------------------------------------------------------

Last updated: 02-11-2026
