# FEMA National Risk Index Data Visualization

## About

This repository contains a data visualization project analyzing FEMA National Risk Index (NRI) scores across U.S. counties, with a focus on comparing California counties to other states.

## Purpose

The purpose of this project is to visualize and compare natural hazard risk scores across U.S. counties to answer the question: **How do FEMA National Risk Index scores for counties in California compare to those in other states?**

## Repository Contents

### File Structure

```         
eds240-nri-acs-viz/
│
├── HW2.qmd                    
├── data/
│   └── NRI_Table_Counties.csv (gitignored)            
└── README.md                 
```

### Key Files

-   **HW2.qmd**: Contains the complete data wrangling and visualization workflow
-   **data/**: Directory containing FEMA NRI county-level data (not tracked in Git)

## Data Access

### Dataset Used

This project utilizes the FEMA National Risk Index Counties dataset:

-   **Description**: County-level data on natural hazard risk across the United States, including Expected Annual Loss, Social Vulnerability, and Community Resilience metrics
-   **Source**: FEMA Resilience Analysis and Planning Tool (RAPT)
-   **Access**: Download via [RAPT NRI Portal](https://hazards.fema.gov/nri/)
-   **Note**: Data file is included in `.gitignore` and not tracked in version control

## How to Run the Code

1.  Fork and clone this repository
2.  Download the NRI Counties data from RAPT (see Data Access section)
3.  Place the CSV file in the `data/` directory
4.  Ensure all required R packages are installed
5.  Open and render `HW2.qmd` in RStudio

## Author

Hylaea Miller

## References & Acknowledgements

### Data Source

-   FEMA. (2025). *National Risk Index* [Data set]. Federal Emergency Management Agency. <https://hazards.fema.gov/nri/>

### Course Materials

-   This project was completed as part of EDS 240: Data Visualization & Communication at Bren School of Environmental Science & Management
-   Assignment details: <https://eds-240-data-viz.github.io/course-materials/assignments/HW2.html>
-   Course instructor: Sam Csik

------------------------------------------------------------------------

Last updated: 01-27-2026
