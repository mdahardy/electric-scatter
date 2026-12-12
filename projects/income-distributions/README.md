
# electric scatter income distributions app

This repo contains the source code for the [income distribution app](https://electricscatter.com/projects/income-distributions) on electric scatter. To run the app locally, launch a local web server in the [root electric scatter directory](https://github.com/mdahardy/electric-scatter).

## notes on data

Data for the density plots was obtained from the [IPUMS CPS](https://cps.ipums.org/cps/) database. The [data_prep/process_data.R](https://github.com/mdahardy/electric-scatter/blob/main/projects/income-distributions/data_prep/process_data.R) script generates income percentiles and cached density estimates from the raw IPUMS data for plotting in the front end. This data is stored in the [processed_data](https://github.com/mdahardy/electric-scatter/tree/main/projects/income-distributions/processed_data) directory with a unique JSON file for every possible demographic combo.

Note that per IPUMS CPS terms, I cannot publicly distribute the raw survey data. However, you can use the [attached codebook](https://github.com/mdahardy/electric-scatter/blob/main/projects/income-distributions/data_prep/ipums_data/cps_00010.xml) to reconstruct the raw data on IPUMS.

* For simplicity, workers with negative incomes are excluded. Note that this only applies to about 0.3% of respondents. 
* A worker's age is defined as one less than their reported age in the survey. This is done as the CPS Annual Social and Economic Supplement (ASEC) is conducted in March or April, and asks respondents about their income during the previous calendar year.
* "All ages" is defined as workers who were at least 17 years old at the time of the survey.
* Note that while FRED uses the same dataset to estimate income statistics, the estimated income percentiles following the "FRED method" are slightly different from their estimates (e.g., see FRED [median income estimates](https://fred.stlouisfed.org/series/MEPAINUSA672N)). These differences are primarily due to different rules for selecting eligible workers (e.g., FRED includes workers 14 and younger before 1980), and because FRED doesn't adjust respondents' ages to match the reported year. 

* The following demographic markers are used to determine race:
    * White: White (race) and non-Hispanic (ethnicity)
    * Black: Black (race) and non-Hispanic (ethnicity)
    * Hispanic: Any race, Hispanic ethnicity. This includes respondents who reported Mexican, Mexican American, Mexicano/Mexicana, Chicano/Chicana, Mexican (Mexicano), Mexicano/Chicano, Puerto Rican, Cuban, Dominican, Salvadorian, Central/South American, Central American (excluding Salvadorian), South American, or other Hispanic origin.

* The following definitions are used for worker selections:
    * Worked full-time, year-round: Respondents who reported working full time and 50 or more weeks during the previous calendar year.
    * In labor force at least six months: The expected sum of weeks unemployed and weeks worked for the previous calendar year is at least 26. Because the ASEC asks respondents to report weeks in bins, the midpoint of each bin is used to approximate the number of weeks a worker spent in that state. For example, if a respondent reported working for between 1 and 13 weeks, I estimated that they worked for 7 weeks.
    * Reported income: All respondents who reported positive income.

Incomes cover calendar years 1970 through 2025 (ASEC survey years 1971 through 2026) and are reported in 2025 dollars.

## notes on density plots

Density plots are constructed using Epanechnikov kernels with a bandwidth of $10,000. To ensure that the area of each density plot over its positive support is constant and reduce bias in the curve from the bounded domain (visualized incomes are not allowed to be negative), the income data are mirrored. That is, data with incomes less than the bandwidth are copied and then appended to the dataset with their incomes multiplied by negative one. The density plots are then constructed by weighting these incomes by the IPUMS [ASECWT variable](https://cps.ipums.org/cps-action/variables/ASECWT#description_section) and estimating the income densities at $2,000 intervals. [d3.curveBasis](https://github.com/d3/d3-shape#curves) is then used to interpolate between these points and generate the final smoothed plot.

## data citation

Sarah Flood, Miriam King, Renae Rodgers, Steven Ruggles, J. Robert Warren, Daniel Backman, Etienne Breton, Grace Cooper, Julia A. Rivera Drew, Stephanie Richards, David Van Riper, and Kari C.W. Williams. IPUMS CPS: Version 14.0 [dataset]. Minneapolis, MN: IPUMS, 2026. https://doi.org/10.18128/D030.V14.0
