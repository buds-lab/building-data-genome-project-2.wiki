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
| meter/metric |        RMSE |   RMSLE |      CVRMSE |          MBE |           R2 |
|-------------:|------------:|--------:|------------:|-------------:|-------------:|
|          all |  68269.9321 |  3.3692 |    832.9655 |      -2.5731 |      -0.2983 |
|  electricity |    628.6275 |  3.0522 |    448.8936 |    -291.5358 |      -6.1489 |
|        water |   3685.3401 |  4.0565 |    433.9316 |     -30.8519 |        -0.59 |
| chilledwater | 119100.8853 |  3.4483 |    492.0633 |       7.9118 |      -0.2947 |
|     hotwater | 187342.7631 |  4.3129 |    262.9923 |      22.2684 |      -0.3038 |
|          gas |   4052.7194 |   4.998 |    281.9594 |      37.1084 |      -0.2829 |
|        steam |   16844.302 |  2.4842 |   1909.9134 |       -155.8 |     -69.1866 |
|        solar | 486112.4057 | 10.6409 | 528346.6115 | -399422.5981 | -13988826.35 |
|   irrigation | 144413.3699 |  9.4489 |  10630.1116 |   -9014.0786 |   -1677.4034 |

**Table 1:** metrics for the short-term winter model, calculated for all meters alltogether and for each one.

## Summer
![shortterm-summer-plot1](https://github.com/buds-lab/building-data-genome-project-2/blob/master/figures/pred_shortterm-summer1.png)<br>
**Figure 1:** `meter_reading` real values and predicted with short-term summermodel v. `timestamp`.<br>
<br>
![shortterm-summer-plot2](https://github.com/buds-lab/building-data-genome-project-2/blob/master/figures/pred_shortterm-summer2.png)<br>
**Figure 2:** `meter_reading` predicted with short-term summer model v. real values.<br>
<br>
| meter/metric |        RMSE |  RMSLE |     CVRMSE |         MBE |           R2 |
|-------------:|------------:|-------:|-----------:|------------:|-------------:|
|          all | 164364.4351 | 4.7604 |    988.885 |     -8.1802 |      -0.3541 |
|  electricity |   4169.0895 | 4.8035 |  2838.8222 |  -2827.0699 |    -223.3112 |
|        water |   4199.0434 |      6 |   892.2488 |   -856.0265 |     -16.4935 |
| chilledwater |  368123.811 |  3.309 |   481.7645 |     10.9303 |      -0.4184 |
|     hotwater |  74251.8465 | 5.2964 |   252.3798 |     10.0226 |       -0.445 |
|          gas |   5580.3758 | 6.3289 |   747.7964 |   -589.2374 |      -4.2171 |
|        steam |   4384.9488 |   5.09 |   1335.356 |  -1263.1466 |     -13.6251 |
|        solar |   4270.3535 | 7.1873 | 68431.6139 | -68431.3637 | -257886.0775 |
|   irrigation |   4525.4839 | 7.3874 |   564.1617 |   -436.2832 |      -1.5034 |

**Table 1:** metrics for the short-term summer model, calculated for all meters alltogether and for each one.