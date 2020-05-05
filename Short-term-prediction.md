A simple short term predictive [LightGBM](https://github.com/microsoft/LightGBM) model can be found in [this notebook](https://github.com/buds-lab/building-data-genome-project-2/blob/master/notebooks/11_Models.ipynb). The model was trained with 30 days in order to predict the 3 days. This was performed fore winter and summer.

![shortterm-split](https://github.com/buds-lab/building-data-genome-project-2/blob/master/figures/split_shorterm.png)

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
* day of the week
* hour of the day

## Final features
* Timestamp*
* Site ID
* Building ID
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

## Winter
![shortterm-winter-plot1](https://github.com/buds-lab/building-data-genome-project-2/blob/master/figures/pred_shortterm-winter1.png)<br>
**Figure 1:** `meter_reading` real values and predicted with short-term winter model v. `timestamp`.<br>
<br>
![shortterm-winter-plot2](https://github.com/buds-lab/building-data-genome-project-2/blob/master/figures/pred_shortterm-winter2.png)<br>
**Figure 2:** `meter_reading` predicted with short-term winter model v. real values.<br>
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

**Table 1:** metrics for the short-term winter model, calculated for all meters alltogether and for each one.

## Summer
![shortterm-summer-plot1](https://github.com/buds-lab/building-data-genome-project-2/blob/master/figures/pred_shortterm-summer1.png)<br>
**Figure 1:** `meter_reading` real values and predicted with short-term summermodel v. `timestamp`.<br>
<br>
![shortterm-summer-plot2](https://github.com/buds-lab/building-data-genome-project-2/blob/master/figures/pred_shortterm-summer2.png)<br>
**Figure 2:** `meter_reading` predicted with short-term summer model v. real values.<br>
<br>
| meter/metric |    RMSE   |  RMSLE |   CVRMSE  |    MBE    |     R2     |
|:------------:|:---------:|:------:|:---------:|:---------:|:----------:|
|      all     | 2071.1156 | 2.3567 |  463.7337 |   3.5827  |   -0.2206  |
|  electricity |  380.3767 | 2.0563 |  227.2087 |  -35.0519 |   0.0725   |
|     water    |  321.4013 | 3.5847 |  260.8688 |  -57.778  |   -0.4347  |
| chilledwater | 1546.4073 | 1.9226 |  187.0834 |  13.4242  |   -0.0956  |
|   hotwater   | 2107.2744 | 3.1337 |  882.3448 |  -19.0282 |   -0.1948  |
|      gas     | 5374.7556 | 3.6037 |  423.2647 |  18.6804  |   -0.2519  |
|     steam    | 4343.0523 | 2.6442 |  418.2913 |  18.5952  |   -0.3755  |
|     solar    |  435.1699 | 4.6649 | 7712.6439 | -6014.786 | -2812.4246 |
|  irrigation  |  633.1089 | 4.8205 |  429.539  |  -69.1279 |   -0.1159  |

**Table 1:** metrics for the short-term summer model, calculated for all meters alltogether and for each one.