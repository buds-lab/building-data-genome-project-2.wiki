### weather_UTC.csv
* <code>timestamp</code>: date and time in the format YYYY-MM-DD hh:mm:ss. UTC timezone.
* <code>site_id</code>: animal-code-name for the site.
* <code>site_timezone</code>: site timezon to convert timestamp.
* <code>airTemperature</code>: The temperature of the air in degrees Celsius (ºC).
* <code>cloudCoverage</code>: Portion of the sky covered in clouds, in [oktas](https://en.wikipedia.org/wiki/Okta).
* <code>dewTemperature</code>: The dew point (the temperature to which a given parcel of air must be cooled at constant pressure and water vapor content in order for saturation to occur) in degrees Celsius (ºC).
* <code>precipDepth1HR</code>: The depth of liquid precipitation that is measured over a one hour accumulation period (mm).
* <code>precipDepth6HR</code>: The depth of liquid precipitation that is measured over a six hour accumulation period (mm).
* <code>seaLvlPressure</code>: The air pressure relative to Mean Sea Level (MSL) (mbar or hPa).
* <code>windDirection</code>: The angle, measured in a clockwise direction, between true north and the direction from which the wind is blowing (degrees).
* <code>windSpeed</code>: The rate of horizontal travel of air past a fixed point (m/s).

### weather.csv
**Note June 2020:** It have been reported by users that the `timestamp`is not correctly aligned with meter data. This is being corrected and in the meantime the original `weather_UTC.csv`can be used (this is, of course, all in UTC)

* <code>timestamp</code>: date and time in the format YYYY-MM-DD hh:mm:ss. Local timezone.
* <code>site_id</code>: animal-code-name for the site.
* <code>airTemperature</code>: The temperature of the air in degrees Celsius (ºC).
* <code>cloudCoverage</code>: Portion of the sky covered in clouds, in [oktas](https://en.wikipedia.org/wiki/Okta).
* <code>dewTemperature</code>: The dew point (the temperature to which a given parcel of air must be cooled at constant pressure and water vapor content in order for saturation to occur) in degrees Celsius (ºC).
* <code>precipDepth1HR</code>: The depth of liquid precipitation that is measured over a one hour accumulation period (mm).
* <code>precipDepth6HR</code>: The depth of liquid precipitation that is measured over a six hour accumulation period (mm).
* <code>seaLvlPressure</code>: The air pressure relative to Mean Sea Level (MSL) (mbar or hPa).
* <code>windDirection</code>: The angle, measured in a clockwise direction, between true north and the direction from which the wind is blowing (degrees).
* <code>windSpeed</code>: The rate of horizontal travel of air past a fixed point (m/s).