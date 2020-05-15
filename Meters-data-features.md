There is a data set for each kind of meter: electricity, hotwater, chilledwater, steam, water, irrigation, solar and gas.
Each data set contains the <code>timestamp</code> in the format YYYY-MM-DD hh:mm:ss (local timezone) and one column per building with the meter reading in KWh. There is a reading per hour. In [meters folder](https://github.com/buds-lab/building-data-genome-project-2/tree/master/data/meters) there are three subfolders:

- [Raw](#raw)
- [Cleaned](#clean)
- [Kaggle](#kaggle)



# Raw <a name="raw"></a>
As the name says, these are the raw data sets, the original data for each meter. All energy meters are in kWh and all volume meters in litres.

# Cleaned <a name="clean"></a>
This folder contains all cleaned meters data sets. The following data was replaced with `NaN`:

- [Outliers](https://github.com/buds-lab/building-data-genome-project-2/blob/master/notebooks/05_Anomaly-detection.ipynb), detected with [Seasonal Hybrid ESD (S-H-ESD)](https://github.com/twitter/AnomalyDetection)
- Zero readings longer than 24 continuous hours: is assumed here that continous zero-readings that long are consequence of a problem in the meter OR that the system is down because of the season.
- Zero readings in electricity: electricity meter reading shouldn't be absolute zero.

In [this notebook](https://github.com/buds-lab/building-data-genome-project-2/blob/master/notebooks/10_Cleaned-dataset.ipynb) can be found the process to create them.

# Kaggke <a name="kaggle"></a>
This is the data set used as public leaderboard for the [Kaggle's ASHRAE great energy predicto III](https://www.kaggle.com/c/ashrae-energy-prediction). This is 2017 meter reading data of [buildings-meters selected](https://github.com/buds-lab/building-data-genome-project-2/wiki/BDG-Kaggle-mapping) for the competition.

