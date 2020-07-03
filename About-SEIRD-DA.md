Welcome to the SEIRD-DA wiki!

# SEIRD model
SEIRD model is a compartment model based on SIR model. Here, S, I, and R are susceptible, infected, and recovered (or removed), respectively. SEIRD model has two additional compartments; E (exposure) and D (death). Transitions among the compartments are described by five parameters: lambda (infection rate, S->E), sigma (crisis rate, E->I), gamma (recovery rate, I->R), delta (death rate, I->D), and mu (recovery rate without experiencing any symptoms, E->R). The model assumes that the recovered will never be infected again and that no pre-symptomatic transmission.

## Observation data
Covid-19 confirmed cases, recovered cases, and deaths for each country are obtained from https://data.humdata.org/dataset/novel-coronavirus-2019-ncov-cases
Population and other metadata (e.g. GDP, etc.) are obtained from https://github.com/owid/covid-19-data/tree/master/public/data
Longitude and latitude data for each country are obtained from available at https://gist.github.com/tadast/8827699, which are used to plot map figures.


# Experimental setting
This study uses ETKF (Bishop et al., 2001), a variant of ensemble Kalman Filter (Evensen, 1994) to estimates the quantity of transition (S->I, E->I, E->R, I->R, I->D) and the parameters of lambda and mu at each analysis step. 

This study assimilates the observation of newly infected (nI), recovered (nI2R), deaths (nD), and the number of infected (I). The observation error is arbitrarily decided to 10 for all the observations. 
 
The ensemble size is 128. No localization is applied. Relaxation to prior spread (Whitaker and Hamill, 2012) with relaxation coefficient of 1 is used to maintain the ensemble spread for the parameters. All the parameters must be within the range of 0-1 by definition. However, DA can occasionally provide the analyses (most likely values estimated by DA) that are outside of the range. Thus, naively using the estimated value for the model integration can degrade the simulation. To prevent for DA to produce unrealistic parameter, the parameters are applied hyperbolic tangent or exponential function before the forecast. After the forecast, they are applied the inverse function. To effectively use observation data, variable localization is applied. In this study, nI observation is used to update all the state transitions and parameters except for nD, nI2R and delta, nI2R observation is used to update all the state transitions and parameters except for nI, nD, and delta, and nD observation is used to all the state transitions and parameters except for nI and nI2R. The relationship -what observation is used to update what variables and parameters- is summarized in l78-l92 in param.py.
 
The simulation starts from the date when the first infected case is reported. Thus the initial value of the I is the reported infected case on the date. The initial value of the E is I multiplied by sigma i.e. expected E that gives reported I. The inial value of S is N-E-I and the others (R and D) are zero.
The parameters are randomly chosen from the triangular distribution whose minimum, mode, and maximum values are decided based on literature. The minimum, mode, and maximum values are summarized in param.py. 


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