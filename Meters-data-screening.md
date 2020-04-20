(incomplete section)

# Normalized consumption
_Normalized consumption_ is the daily energy consumption per area unit (square feet) of the building. For the plot in _Figure 1_ is used the raw meter data, without processing outliers or missing values. Buildings (y axis) are ordered by normalized consumption.<br>

![Normalized consumption](https://github.com/buds-lab/building-data-genome-project-2/blob/master/figures/nornalizedConsumption_all.jpg)<br>
**Figure 1:** normalized consumption for each kind of meter during the years 2016-2017.<br>

# Data quaility
This screening has the purpose to identify the quality of the data (missing values, outliers, zero readings) in a glance. Outliers in the raw meters dataset were detected using the [Seasonal Hybrid ESD (S-H-ESD)](https://github.com/twitter/AnomalyDetection) developed by [Twitter](https://blog.twitter.com/engineering/en_us/a/2015/introducing-practical-and-robust-anomaly-detection-in-a-time-series.html). This part was implemented in R language, the process can be found [here](https://github.com/buds-lab/building-data-genome-project-2/blob/master/notebooks/04_Anomaly-detection.html). Buildings (y axis) are ordered by quantity og "good data".<br>
![dataQuality](https://github.com/buds-lab/building-data-genome-project-2/blob/master/figures/dataQuality_all.jpg)<br>
**Figure 2:** Data quality heatmap for each kind of meter.<br>

# Weather sensitivity
Weahter senstivity is the correlation (Spearman Rank Coefficient was used here) between the energy consumption (KWh) and the outside air temperature (ªC). A positive correlation implies high energy consumption when the outside temperature rise (i.e., cooling energy). Oposite to this, a negative correlation is energy used in heating. Buildings (y axis) are ordered from negative to positive correlation.<br>
![Weather Sensitivity](https://github.com/buds-lab/building-data-genome-project-2/blob/master/figures/weatherSensitivity_all.jpg)<br>
**Figure 3:** Weather sensitivity screening for each kind of meter.<br>

# Breakout detection
![Breakout]()<br>
**Figure 4:** <br>

# Bibliography
* Miller, C., 2017. Screening Meter Data: Characterization of Temporal Energy Data from Large Groups of Non-Residential Buildings. ETH Zürich, Zurich, Switzerland.
* Miller, Clayton & Schlueter, Arno. (2015). Forensically discovering simulation feedback knowledge from a campus energy information system. 10.13140/RG.2.1.2286.0964.