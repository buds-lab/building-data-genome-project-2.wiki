# Normalized consumption
_Normalized consumption_ is the daily energy consumption per area unit (square feet) of the building. For the plot in _Figure 1_ is used the raw meter data, without processing outliers or missing values. Buildings (y axis) are ordered by normalized consumption.<br>

![Normalized consumption](https://github.com/buds-lab/building-data-genome-project-2/blob/master/figures/nornalizedConsumption_all.jpg)<br>
**Figure 1:** normalized consumption for each kind of meter during the years 2016-2017. Buildings are sorted (bottom to top) from lowest to highest sum of normalized consumption.<br>

# Data quaility
This screening has the purpose to identify the quality of the data (missing values, outliers, zero readings) in a glance. Outliers in the raw meters dataset were detected using the [Seasonal Hybrid ESD (S-H-ESD)](https://github.com/twitter/AnomalyDetection) developed by [Twitter](https://blog.twitter.com/engineering/en_us/a/2015/introducing-practical-and-robust-anomaly-detection-in-a-time-series.html). This part was implemented in R language, the process can be found [here](https://github.com/buds-lab/building-data-genome-project-2/blob/master/notebooks/04_Anomaly-detection.html). Buildings (y axis) are ordered by quantity og "good data".<br>
![dataQuality](https://github.com/buds-lab/building-data-genome-project-2/blob/master/figures/dataQuality_all.jpg)<br>
**Figure 2:** Data quality plot of each meter type. Sorted (bottom-to-top) according to increasing number of "good data".<br>

# Weather sensitivity
Weahter senstivity is the correlation (Spearman Rank Coefficient was used here) between the energy consumption (KWh) and the outside air temperature (ªC). A positive correlation implies high energy consumption when the outside temperature rise (i.e., cooling energy). Oposite to this, a negative correlation is energy used in heating. Buildings (y axis) are ordered from negative to positive correlation.<br>
![Weather Sensitivity](https://github.com/buds-lab/building-data-genome-project-2/blob/master/figures/weatherSensitivity_all.jpg)<br>
**Figure 3:** Weather sensitivity plot of each meter type. Spearman rank coefficient was calculated between the meter reading (KWh) and the outside air temperature (ºC) for each month. Sorted (bottom-to-top) according to increasing sum of coefficients.<br>

# Breakout detection
A breakout occurs when value in a time serie exits an area pattern; a breakout is typically characterized by two steady states and an intermediate transition period. For breakouts detection in the raw meters dataset was used the [Breakout Detection package](https://github.com/twitter/BreakoutDetection) developed by Twitter, choosing 168 points (a week) as minimum to define a gap. A brief introduction about this package can be found [here](https://blog.twitter.com/engineering/en_us/a/2014/breakout-detection-in-the-wild.html). Cleaned meter data (outliers and 24hs zero readings removed) are used for this analysis. This was implemented in R language, the process can be found [here](https://github.com/buds-lab/building-data-genome-project-2/blob/master/notebooks/08_BreakOut-detection.Rmd).<br>

![Breakout](https://github.com/buds-lab/building-data-genome-project-2/blob/master/figures/breakOut_all.jpg)<br>
**Figure 4:** Breakout detection heatmap sorted (bottom-to-top) according to increasing number of breakouts detected.<br>

# Bibliography
* Miller, C., 2017. Screening Meter Data: Characterization of Temporal Energy Data from Large Groups of Non-Residential Buildings. ETH Zürich, Zurich, Switzerland.
* Miller, Clayton & Schlueter, Arno. (2015). Forensically discovering simulation feedback knowledge from a campus energy information system. 10.13140/RG.2.1.2286.0964.