Welcome to the SEIRD-DA wiki!

## Requirement to run the model
Python3 with modules of numpy, pandas, and matplotlib

## Input
### Covid-19 confirmed cases, recovered cases, and deaths
* time_series_covid19_XXX_global_iso3_regions.csv (available at https://data.humdata.org/dataset/novel-coronavirus-2019-ncov-cases)
### Population and the other metadata
* owid-covid-data.csv (available at https://github.com/owid/covid-19-data/tree/master/public/data)
### Longitude and latitude (used for plotting figures)
* countries_codes_and_coordinates.csv (available at https://gist.github.com/tadast/8827699)

## How to install SEIRD-DA
`mkdir ${modeltop}`
`cd ${modeltop}`
`git clone https://github.com/ats-okazaki/SEIRD-DA.git`
`cd src`
`vi drive_SEIRD_EnKF_v2.py`
`python3 drive_SEIRD_EnKF_v2.py`

## Output
* timeseries of S,E,I,R,D,N,lambda,delta in csv and npy format will be output at the specified directory