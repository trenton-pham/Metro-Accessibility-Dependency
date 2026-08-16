# Seattle Metro Accessibility & Dependency Spatial Analysis
## Background
The Seattle Metro is one of the most relied on public transportation system in any metropolitan city nationally, known specifically for its vast accessibility due to Seattle's dense geography. Most recently, in March 2026, Link expanded its light rail system east, connecting Seattle to neighboring cities such as Bellevue, Redmond, and Kirkland.

## Project Overview
This analysis investigates transit accessibility based on walking distance, transit dependency, and residential density within a census block. The main objective is to potentially identify gaps in Seattle's public transit system in terms of accessibility in areas that are highly dependent on public transit and contain highly concentrated housing.

**Research Question:**
How well does Seattle's transit system provide access to neighborhoods with high residential density and high potential dependence on public transportation?

The analysis focuses on three primary factors:
- Residential density
- Transit dependency
- Transit accessibility

## Tech Stack
| Component | Technology |
| -------- | -------- | 
| Cleaning, Feature Engineering | Python |
| EDA, Buffers, Spatial Joins, Geometry, Clipping, Symbology, Classification | ArcGIS Pro |
| Data Source | Seattle Open Data Portal, King County GIS Open Data Center |

## Resulting Maps
![Project Screenshot](images/FinalMap1.pdf)
![Project Screenshot](images/FinalMap2.pdf)

## Findings
- Strong multimodal access lies around downtown and portions of the light rail station's buffer, while many high-need areas primarily rely on buses.
- No areas display mismatches between transit access and combination of high residential density and high potential dependence on public transit, meaning all areas are served public transit solutions in some form.

## Conclusion
Seattle's transit system provides geographic access to many areas with high residential density and high potential transit dependency, but the distribution of transit accessibility varies across Seattle.

## Predictions/Theory
Light rail expansion to West/Northwest Seattle could potentially open up opportunities for higher residential concentration within those areas, along with increased public transit dependence.

## Limitations
- Buffering may not capture realistic walking distance due to pedestrian accessibility
- Transit frequency can vary between transit stations

## Credits & Sources
- Seattle Open Data Portal
    - Census Block Groups Seattle Neighborhoods: https://data-seattlecitygis.opendata.arcgis.com/datasets/SeattleCityGIS::2020-census-block-groups-top-50-american-community-survey-data-with-seattle-neighborhoods/about
    - Link light rail stations: https://data-seattlecitygis.opendata.arcgis.com/datasets/light-rail-stations-1/about
- King County GIS Open Data Center
    - Bus stops: https://www5.kingcounty.gov/SDC/?Layer=transitstop_point

## Author
**Trenton Pham** <br>
Data Science @ UC San Diego