[Raw _meters_](https://github.com/buds-lab/building-data-genome-project-2/tree/master/data/meters/raw) data sets contains one meter reading (in KWh) per hour during the years 2016-2017; there is one data set per kind of meter. Code for this exploratory data analysis is available in [this notebook](https://github.com/buds-lab/building-data-genome-project-2/blob/master/notebooks/03_EDA-meter-reading.ipynb).

- [Distribution plot](#distplot)
- [Temporal Analysis](#temp)
   - [Monthly behaviour](#monthly)
   - [Hourly behaviour](#hourly)
   - [Daily (weekday) behaviour](#daily)

# Distribution plot <a name="distplot"></a>
In _Figure 1_ are shown the histograms for each meter with logarithmic transformation. To each value 1 was add, in order to avoid zero reading points.<br>
![meters type](https://github.com/buds-lab/building-data-genome-project-2/blob/master/figures/meters_hist.png)<br>
<b>Figure 1:</b> meter reading (KWh) histogram for each kind of meter.

# Temporal analysis <a name="temp"></a>
Monthly, hourly and daily (weekday) behaviour plots are shown in the following sections. In all cases medians of the two years data are used.

## Monthly behaviour <a name="monthly"></a>
![meters type](https://github.com/buds-lab/building-data-genome-project-2/blob/master/figures/meters_month.png)<br>
<b>Figure 2:</b> Monthy behaviour (median). 

### By meter
![meters type](https://github.com/buds-lab/building-data-genome-project-2/blob/master/figures/meters_month_metertype.png)<br>
<b>Figure 3:</b> Monthly behaviour by meter.

### By primary space usage
![meters type](https://github.com/buds-lab/building-data-genome-project-2/blob/master/figures/meters_month_usage.png)<br>
<b>Figure 4:</b> Monthly behaviour by primary space usage.


## Hourly behaviour <a name="hourly"></a>
![meters type](https://github.com/buds-lab/building-data-genome-project-2/blob/master/figures/meters_hour.png)<br>
<b>Figure 5:</b> Hourly behaviour (median).

### By meter
![meters type](https://github.com/buds-lab/building-data-genome-project-2/blob/master/figures/meters_hour_metertype.png)<br>
<b>Figure 6:</b> Hourly behaviour by meter.

### By primary space usage
![meters type](https://github.com/buds-lab/building-data-genome-project-2/blob/master/figures/meters_hour_usage.png)<br>
<b>Figure 7:</b> Hourly behaviour by primary space usage.


## Daily behaviour (day of the week) <a name="daily"></a>
![meters type](https://github.com/buds-lab/building-data-genome-project-2/blob/master/figures/meters_weekday.png)<br>
<b>Figure 8:</b> Daily (weekday) behaviour (median).

### By meter
![meters type](https://github.com/buds-lab/building-data-genome-project-2/blob/master/figures/meters_weekday_metertype.png)<br><br>
<b>Figure 9:</b> Daily (weekday) behaviour by meter.

### By primary space usage
![meters type](https://github.com/buds-lab/building-data-genome-project-2/blob/master/figures/meters_weekday_usage.png)<br>
<b>Figure 10:</b> Daily (weekday) behaviour by primary space usage.