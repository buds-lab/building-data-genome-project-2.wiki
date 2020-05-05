There is a data set for each kind of meter: electricity, hotwater, chilledwater, steam, water, irrigation, solar and gas.
Each data set contains the <code>timestamp</code> in the format YYYY-MM-DD hh:mm:ss (local timezone) and one column per building with the meter reading in KWh. There is a reading per hour. In [meters folder](https://github.com/buds-lab/building-data-genome-project-2/tree/master/data/meters) there are three subfolders:
- [Raw](#raw)
- [Screening](#screen)
- [Cleaned](#clean)

# Raw <a name="raw"></a>
As the name says, these are the raw data sets, the original data for each meter.

# Screening <a name="screen"></a>
### Anomalies
 This folder contains a file for each meter, with atypical values marked. Outliers in the raw meters data set were detected using the [Seasonal Hybrid ESD (S-H-ESD)](https://github.com/twitter/AnomalyDetection) developed by [Twitter](https://blog.twitter.com/engineering/en_us/a/2015/introducing-practical-and-robust-anomaly-detection-in-a-time-series.html). This part was implemented in R language, the process can be found [here](https://github.com/buds-lab/building-data-genome-project-2/blob/master/notebooks/04_Anomaly-detection.ipynb).<br>

### Breakout
This folder contains a file for each meter, with marked values where a breakout is detected. For breakouts detection in the cleaned meters data set was used the [Breakout Detection package](https://github.com/twitter/BreakoutDetection) developed by Twitter, choosing 168 points (a week) as minimum to define a gap. A brief introduction about this package can be found [here](https://blog.twitter.com/engineering/en_us/a/2014/breakout-detection-in-the-wild.html). Cleaned meter data (outliers and 24hs zero readings removed) are used for this analysis. This was implemented in R language, the process can be found [here](https://github.com/buds-lab/building-data-genome-project-2/blob/master/notebooks/09_BreakOut-detection.ipynb).<br>

# Cleaned <a name="clean"></a>
This folder contains all cleaned data sets: outliers and whole-day zero readings removed. In [this notebook](https://github.com/buds-lab/building-data-genome-project-2/blob/master/notebooks/05_Cleaned-dataset.ipynb) can be found the process to create them.

