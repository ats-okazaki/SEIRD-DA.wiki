Welcome to the SEIRD-DA wiki!

# SEIRD model
SEIRD model is a compartment model based on SIR model. Here, S, I, and R are susceptible, infected, and recovered (or removed), respectively. SEIRD model has two additional compartments; E (exposure) and D (death). Transitions among the compartments are described by five parameters: lambda (infection rate, S->E), sigma (crisis rate, E->I), gamma (recovery rate, I->R), delta (death rate, I->D), and mu (recovery rate without experiencing any symptoms, E->R). The model assumes that the recovered will never be infected again and that no pre-symptomatic transmission.

# Data Assimilation
ETKF (Bishop et al., 2001), a variant of ensemble Kalman Filter (Evensen, 1994) is use. This DA estimates the quantity of transition (S->I, E->I, E->R, I->R, I->D) and all the parameters at each analysis step. No localization is applied. Relaxation to prior spread (Whitaker and Hamill, 2012) with relaxation coefficient of 1 is used to maintain the ensemble spread of the parameters. All the parameters must be within the range of 0-1 by definition. However, DA can occasionally provide the analyses (most likely values estimated by DA) that are outside of the range. Thus, naively using the estimated value degrade the simulation. To prevent for DA to produce unrealistic parameter, the parameters are applied hyperbolic tangent or exponential function before the forecast. After the forecast, they are applied the inverse function. To effectively use observation data, variable localization is applied. 

# Experimental setting
The simulation starts from the date when the first infected case is reported. Thus the initial value of the I is the reported infected case on the date. The initial value of the E is I multiplied by sigma i.e. expected E that gives reported I. The inial value of S is N-E-I and the others (R and D) are zero.
The parameters are randomly chosen from the triangular distribution whose minimum, mode, and maximum values are decided based on literature.

## Observation data
Newly infected, recovered, deaths, and the number of infected are assimilated. The observation error is arbitrarily decided to 10 for all the observations.  

# How to run SEIRD-DA
## Requirement to run the model
Python3 with modules of numpy, pandas, and matplotlib

## Input data
### Covid-19 confirmed cases, recovered cases, and deaths
* time_series_covid19_XXX_global_iso3_regions.csv (available at https://data.humdata.org/dataset/novel-coronavirus-2019-ncov-cases)
### Population and the other metadata
* owid-covid-data.csv (available at https://github.com/owid/covid-19-data/tree/master/public/data)
### Longitude and latitude (used for plotting figures)
* countries_codes_and_coordinates.csv (available at https://gist.github.com/tadast/8827699)

## Output data
Timeseries of S,E,I,R,D,N,lambda,delta in csv and npy format will be output at the specified directory