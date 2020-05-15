# Normalized consumption
_Normalized consumption_ is the daily energy consumption (KWh) per area unit (square meters) of the building. You can replicate the plot shown in _Figure 1_ following [this notebook](https://github.com/buds-lab/building-data-genome-project-2/blob/master/notebooks/04_Normalized-consumption.ipynb).

>**Input data:** raw meter data was used, without processing outliers or missing values.<br>
>1. Calculate daily sum of energy consumption
>2. Calculate daily normalized consumption: daily consumption by area unit of the building
>3. Min-max scaler
>4. Plot daily normalized consumption on heatmap

![Normalized consumption](https://github.com/buds-lab/building-data-genome-project-2/blob/master/figures/normalizedConsumption_all.jpg)<br>
**Figure 1:** normalized consumption for each kind of meter during the years 2016-2017, scaled by min-max. Buildings are sorted (bottom to top) from lowest to highest -scaled- daily normalized consumption.<br>

# Data quaility
This screening has the purpose to identify the quality of the data (missing values, outliers, zero readings) in a glance. You can replicate the plot shown in _Figure 2_ following [this notebook](https://github.com/buds-lab/building-data-genome-project-2/blob/master/notebooks/06_Data-quality.ipynb).<br>

>**Input data:** raw meter data was used and processed before plotting.<br>
>1. Detect atypical data. Outliers in the raw meters dataset were detected using the [Seasonal Hybrid ESD (S-H-ESD)](https://github.com/twitter/AnomalyDetection) developed by [Twitter](https://blog.twitter.com/engineering/en_us/a/2015/introducing-practical-and-robust-anomaly-detection-in-a-time-series.html). This part was implemented in R language, the process can be found [here](https://github.com/buds-lab/building-data-genome-project-2/blob/master/notebooks/05_Anomaly-detection.ipynb).<br>
**Note:** detecting outliers in all the meters data sets can take a couple of hours, go cook dinner while you wait. 
>2. Label outliers, missing values, zero-values and "good data"
>3. Plot labels on heatmap

![dataQuality](https://github.com/buds-lab/building-data-genome-project-2/blob/master/figures/dataQuality_all.jpg)<br>
**Figure 2:** Data quality plot of each meter type. Sorted (bottom-to-top) according to increasing number of "good data".<br>

# Weather sensitivity
Weahter senstivity is the correlation ([Spearman's Rank Coefficient](https://en.wikipedia.org/wiki/Spearman%27s_rank_correlation_coefficient) was used here) between the energy consumption (KWh) and the outside air temperature (ªC). A positive correlation implies high energy consumption when the outside temperature rise (i.e., cooling energy). Oposite to this, a negative correlation is energy used in heating. Buildings (_y_ axis) are ordered from negative to positive correlation sum. You can replicate the plot shown in _Figure 3_ following [this notebook](https://github.com/buds-lab/building-data-genome-project-2/blob/master/notebooks/07_Weather-sensitivity.ipynb).<br>

>**Input data:** raw meter data was used and processed before plotting (outliers and 24 hours zero readings removed).<br>
>1.  Add to meter dataset, site ID (metadata dataset) and outside air temperature (weather dataset) columns.
>2. Calculate [_Spearman's rank correlation coefficient_](https://en.wikipedia.org/wiki/Spearman%27s_rank_correlation_coefficient) between the meter reading and the outside air temperature, for each month-building
>3. Plot correlation coefficient on heatmap

![Weather Sensitivity](https://github.com/buds-lab/building-data-genome-project-2/blob/master/figures/weatherSensitivity_all.jpg)<br>
**Figure 3:** Weather sensitivity plot of each meter type. _Spearman's rank coefficient_ was calculated between the meter reading (KWh) and the outside air temperature (ºC) for each month and building. Sorted (bottom-to-top) according to increasing sum of coefficients.<br>

# Breakout detection
A breakout occurs when value in a time serie exits an area pattern; a breakout is typically characterized by two steady states and an intermediate transition period. For breakouts detection in the raw meters dataset was used the [Breakout Detection package](https://github.com/twitter/BreakoutDetection) developed by Twitter, choosing 168 points (a week) as minimum to define a gap. A brief introduction about this package can be found [here](https://blog.twitter.com/engineering/en_us/a/2014/breakout-detection-in-the-wild.html). Raw meter data are used for this analysis. This was implemented in R language, the process can be found [here](https://github.com/buds-lab/building-data-genome-project-2/blob/master/notebooks/08_BreakOut-detection.ipynb). You can replicate the plot shown in _Figure 4_ following this [notebook](https://github.com/buds-lab/building-data-genome-project-2/blob/master/notebooks/09_BreakOut-plot.ipynb).<br>

>**Input data:** raw meter data was used.<br>
>1. Detect breakouts.<br>
**Note:** detecting breakouts in all the meters data sets can take days, go watch the Sopranos while you wait (the whole show). Or, you can run it in several R sessions at the same time (that's up to your number of cores).
>2. Label each point to the gap it belong to (gaps are numbered starting from 0)
>3. Plot labels on heatmap

![Breakout](https://github.com/buds-lab/building-data-genome-project-2/blob/master/figures/breakOut_all.jpg)<br>
**Figure 4:** Breakout detection heatmap sorted (bottom-to-top) according to increasing number of breakouts detected.<br>

# Bibliography
* Miller, C., 2017. Screening Meter Data: Characterization of Temporal Energy Data from Large Groups of Non-Residential Buildings. ETH Zürich, Zurich, Switzerland.
* Miller, Clayton & Schlueter, Arno. (2015). Forensically discovering simulation feedback knowledge from a campus energy information system. 10.13140/RG.2.1.2286.0964.