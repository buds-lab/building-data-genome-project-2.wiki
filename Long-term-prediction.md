A simple long term predictive [LightGBM](https://github.com/microsoft/LightGBM) model can be found in [this notebook](https://github.com/buds-lab/building-data-genome-project-2/blob/master/notebooks/11_Models.ipynb). The model was trained with one year data (2016) in order to predict the following year (2017).

![longterm-split](https://github.com/buds-lab/building-data-genome-project-2/blob/master/figures/split_longterm.png)

* [Features](#features)
* [Parameters](#parameters)
* [Results](#results)

# Features <a name="features"></a>
Based on the [exploratory data analysis](https://github.com/buds-lab/building-data-genome-project-2/blob/master/notebooks/03_EDA-meter-reading.ipynb) a simple feature engineering was performed. Based on EDA of meter readings:

* Healthcare and Utility usages shows the highest meter reading values
* Steam meter shows the highest meter reading values
* Monthly behaviour (meter-reading median):
   * Utility usage peaks in April-March
   * Chilledwater meter shows higher values in warm season
   * Steam meter shows lower values in April-October
* Hourly behaviour (meter-reading median):
   * Higher values from 6 hs to 19 hs
   * Utility usage shows oposite tendency
   * Steam meter pikes from 5 hs to 8 hs
* Weekday behaviour: lowers during weekends

In the following section can be found the features selected, transformed and created.

## Selection
the following features were selected from each data set:

* **Building metadata**
   * Building ID* 
   * Site ID*
   * Primary space usage
   * Building size (sqft)
* **Weather data**
   * Timestamp*
   * Site ID*
   * Air temperature
* **Meter reading data**
   * Timestamp*
   * Building ID*
   * meter
   * meter reading (target)

## Transformation
The following features were transformed:
* `primaryspaceusage` categories (16) were reduced to _healthcare_, _utility_ and _other_
* `meter` categories (8) were preserved

## Creation
The following features were created:
* month
* day of the week
* hour of the day

## Final features
* Timestamp*
* Site ID
* Building ID
* Month
* Hour
* Day of the week
* Usage (3 levels: healthcare, utility, other)
* Building size (sqft)
* Air temperature
* Meter (8 levels)
* Meter reading / target

# Parameters <a name="parameters"></a>
Parameters for this model were not tuned, but were manually modified to perform better than default. 

* "objective": "regression"
* "metric": "rmse"
* "random_state": 55
* "learning_rate": 0.01, (default 0.1)
* "max_bin": 761 (default 255)
* "num_leaves": 2197 (default 31)

# Results <a name="results"></a>
Performance, as expected, was poor for this model. It can be used as baseline for more complex models.

![longterm-plot](https://github.com/buds-lab/building-data-genome-project-2/blob/master/figures/pred_longterm1.png)<br>
**Figure 1:** `meter_reading` real values and predicted with long-term model v. `timestamp`.<br>
<br>
![longterm-plot](https://github.com/buds-lab/building-data-genome-project-2/blob/master/figures/pred_longterm2.png)<br>
**Figure 2:** `meter_reading` predicted with long-term model v. real values.<br>
<br>
| meter/metric |    RMSE    |  RMSLE |  CVRMSE  |     MBE    |     R2     |
|:------------:|:----------:|:------:|:--------:|:----------:|:----------:|
|      all     |  3831.5138 | 2.2959 | 623.4149 |   9.9189   |   -0.5065  |
|  electricity |  1607.4724 | 1.9544 | 997.5771 |  -52.7746  |  -13.1902  |
|     water    |  1227.8192 |  3.188 |  509.327 |  -82.7717  |   -1.4441  |
| chilledwater |  563.4288  | 2.3675 | 237.6128 |   -2.6498  |   -0.2039  |
|   hotwater   |  3255.7233 |  2.559 | 610.3832 |   4.0767   |   -0.8874  |
|      gas     | 10667.4185 | 3.7372 | 377.3135 |   53.8938  |   -0.4263  |
|     steam    |  8013.8676 | 2.2772 | 298.3749 |   19.2619  |   -0.5195  |
|     solar    |  7031.8424 | 6.7638 | 9612.585 | -6242.3433 | -3676.7119 |
|  irrigation  |  1033.255  | 5.0032 | 382.8758 |  -124.0188 |   -1.1494  |

**Table 1:** metrics for the long-term model, calculated for all meters alltogether and for each one.