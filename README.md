# Los Angeles Urban Heat Analysis Surrounding Olympics 2028 Facilities 

<img width="4096" height="2304" alt="LA" src="https://github.com/user-attachments/assets/85ab5312-5e2d-424f-9041-d9afba3c6c97" />


## About

As Los Angeles prepares to host the 2028 Summer Olympics, extreme summer heat presents a growing concern for the health and safety of athletes, workers, and spectators. This analysis uses Landsat surface temperature data to compare the average temperatures at LA28 facilities with the average temperature across the Los Angeles urban area. The goal is to identify which Olympic venues are in relatively hotter locations and assess potential heat exposure across the LA region.

## Purpose

The purpose of this analysis is to integrate Landsat surface temperature data, a Los Angeles urban area boundary dataset, and LA28 facility location data to quantify relative heat exposure across Olympic venues. Using a 500-meter buffer around each facility, average surface temperatures are calculated and compared to the overall average surface temperature of the Los Angeles urban area. This approach identifies which venues are located in relatively hotter or cooler areas and measures the magnitude of those temperature differences.

## Overview of Repository
```{text}
LA-urban-heat-analysis
│--  README.md
│--  urban_heat_LA28.ipynb
│--  .gitignore
```

## Highlights

- Landsat surface temperature data was sourced from the Microsoft Planetary Computer using a Los Angeles bounding box, a summer date range, and a cloud cover filter to capture conditions representative of a hot Los Angeles summer. The resulting output was a raster dataset of land surface temperature across the Los Angeles urban area.

- Facility locations were converted from a CSV file into a GeoDataFrame and visualized alongside the Landsat surface temperature raster and Los Angeles urban boundary data to provide spatial context for the analysis.

- A 500-meter buffer was generated around each Olympic facility, and a loop was used to calculate the average surface temperature within each buffer. These values were then compared to the average surface temperature of the Los Angeles urban area to quantify relative heat exposure.

- The final map displays Olympic facilities over a basemap, with points symbolized according to their temperature difference from the Los Angeles urban average, highlighting facilities located in relatively hotter or cooler areas.

## About the Data

Landsat Collection 2 Level-2 Surface Temperature Data from the Microsoft Planetary Computer were used to measure land surface temperatures across the Los Angeles urban area. This is downloaded through a link from the Microsoft Planetary Computer website: https://planetarycomputer.microsoft.com/api/stac/v1.

The Los Angeles urban area boundary from the 2026 U.S. Census TIGER/Line shapefiles was used to define the study area and calculate the average urban surface temperature. This is downloaded from the 2026 urban areas TIGER shapefiles (https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2026.html#form-dropdown-790442341).

LA28 facility location data containing 19 permanent Olympic venues were used to identify facility locations and create 500-meter buffers for temperature comparisons. This was downloaded through a google drive provided by the UCSB EDS 220 course: la28-facilities.csv.

## References

Galaz García, C. (2026). EDS 220 – Working with environmental datasets. Master of Environmental Data Science, University of California, Santa Barbara. Avaliable: https://meds-eds-220.github.io/MEDS-eds-220-course/

U.S. Geological Survey, “Landsat Collection 2 Level-2,” Microsoft Planetary Computer. 2026. doi: 10.5066/P9OGBGM6. Available: https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2. [Accessed: Nov. 24, 2026]

U.S. Census Bureau, “TIGER/Line Shapefiles: 2020 Census Urban Areas (2026).” U.S. Census Bureau, 2026. Available: https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2026.html. [Accessed: Nov. 24, 2026]

LA28, “Venues,” LA28. 2026. Available: https://la28.org/en/games-plan/venues.html. [Accessed: Nov. 24, 2026]

Wikipedia contributors, “Venues of the 2028 Summer Olympics and Paralympics,” Wikipedia. 2026. Available: https://en.wikipedia.org/wiki/Venues_of_the_2028_Summer_Olympics_and_Paralympics. [Accessed: Nov. 24, 2026]

## Author
[Nina Berry](https://github.com/nberry18/LA-urban-heat-analysis)
