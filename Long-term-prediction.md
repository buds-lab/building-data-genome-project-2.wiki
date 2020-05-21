A simple long term predictive [LightGBM](https://github.com/microsoft/LightGBM) model can be found in [this notebook](https://github.com/buds-lab/building-data-genome-project-2/blob/master/notebooks/11_Models.ipynb). The model was trained with one year data (2016) in order to predict the following year (2017).

![longterm-split](https://github.com/buds-lab/building-data-genome-project-2/blob/master/figures/split_longterm.png)

* [Features](#features)
* [Parameters](#parameters)
* [Results](#results)

# Features <a name="features"></a>
Based on the [exploratory data analysis](https://github.com/buds-lab/building-data-genome-project-2/blob/master/notebooks/03_EDA-meter-reading.ipynb) a simple feature engineering was performed. Based on EDA of meter readings:

*   _Healthcare_, _Food sales and services_ and _Utility_ usages shows the highest meter reading values.
*   _Hotwater_ meter shows the highest meter reading values.
*   Monthly behaviour (meter-reading median) shows higher readings in warm season.
*   Hourly behaviour (meter-reading median) shows gihger values from 6 to 19 hs.
*   Weekday behaviour: lowers during weekends.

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
* `primaryspaceusage` categories (16) were reduced to _healthcare_, _food sales and services_, _utility_ and _other_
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
* Usage (4 levels: healthcare, food, utility, other)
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

![longterm-plot1](https://github.com/buds-lab/building-data-genome-project-2/blob/master/figures/pred_longterm1.png)<br>
**Figure 1:** `meter_reading` real values and predicted with long-term model v. `timestamp`.<br>
<br>
![longterm-plot2](https://github.com/buds-lab/building-data-genome-project-2/blob/master/figures/pred_longterm2.png)<br>
**Figure 2:** `meter_reading` predicted with long-term model v. real values.<br>
<br>
| meter/metric |        RMSE |  RMSLE |     CVRMSE |         MBE |         R2 |
|-------------:|------------:|-------:|-----------:|------------:|-----------:|
|          all |  65460.3931 |  4.737 |   528.2303 |    -16.5143 |     0.6596 |
|  electricity |   4316.0369 | 4.8547 |  3146.8697 |  -3143.1904 |  -273.9723 |
|        water |   4256.6092 | 5.8138 |   809.1156 |   -777.5586 |    -6.6085 |
| chilledwater | 128476.8708 |  3.764 |   238.6157 |     11.0402 |     0.7367 |
|     hotwater | 123300.5276 | 4.0173 |   205.3545 |     18.9012 |     0.3901 |
|          gas |   4402.2077 | 6.0599 |   567.2307 |   -529.1096 |    -2.2159 |
|        steam |  75462.4371 | 4.4823 | 14506.9834 |  -1271.1539 |  -2125.352 |
|        solar |   4469.4467 | 6.9688 | 13152.5421 | -13150.5628 | -4213.7173 |
|   irrigation |   4810.8152 | 7.3293 |   583.5642 |   -466.6651 |    -1.6844 |

**Table 1:** metrics for the long-term model, calculated for all meters alltogether and for each one.