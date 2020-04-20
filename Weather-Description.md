[_Weather_](https://github.com/buds-lab/building-data-genome-project-2/tree/master/data/weather) dataset contains [10 features](https://github.com/buds-lab/building-data-genome-project-2/wiki/Weather-features) describing the weather for each site [(19 in total)](https://github.com/buds-lab/building-data-genome-project-2/wiki/BDG-Kaggle-mapping) during the years 2016-2017. All sites are located in northern hemisphere. Code for this exploratory data analysis is available in [this notebook](https://github.com/buds-lab/building-data-genome-project-2/blob/master/notebooks/02_EDA-weather.ipynb).

- [Distribution plot](#distplot)
- [Correlation plot](#corr)
- [Temporal Analysis](#temp)
   - [Monthly behaviour](#monthly)
   - [Hourly behaviour](#hourly)
- [Comparisson by year](#comp)

# Distribution plot  <a name="distplot"></a>
![weather features](https://github.com/buds-lab/building-data-genome-project-2/blob/master/figures/weather_features.png)<br>
<b>Figure 1:</b> Distribution plot of selected features.

# Correlation plot <a name="corr"></a>
![correlation plot](https://github.com/buds-lab/building-data-genome-project-2/blob/master/figures/weather_corr.png)<br>
<b>Figure 2:</b> correlation plot of weather continuous features.

# Temporal analysis <a name="temp"></a>
Monthly and hourly behaviour plots for each feature are shown in _Figure 3_ and _Figure 4_. This are the medians of the two years data and all sites.
## Monthly behaviour <a name="monthly"></a>
![monthly](https://github.com/buds-lab/building-data-genome-project-2/blob/master/figures/weather_month.png)<br>
<b>Figure 3:</b> monthly behaviour of weather features (median).

## Hourly behaviour <a name="hourly"></a>
![hourly](https://github.com/buds-lab/building-data-genome-project-2/blob/master/figures/weather_hour.png)<br>
<b>Figure 4:</b> hourly behaviour of weather features (median).

# Comparisson by year <a name="comp"></a>
![year](https://github.com/buds-lab/building-data-genome-project-2/blob/master/figures/weather_year.png)<br>
<b>Figure 5:</b> comparisson of weather features distribution of years 2016 and 2017.