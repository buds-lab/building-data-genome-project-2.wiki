<ul>
<li><code>timestamp</code>: date and time in the format YYYY-MM-DD hh:mm:ss. Local timezone.</li>
<li><code>site_id</code>: animal-code-name for the site.</li>
<li><code>apparentTemperature</code>: The apparent (or “feels like”) temperature in degrees Fahrenheit (ºF).</li>
<li><code>cloudCover</code>: The percentage of sky occluded by clouds, between <code>0</code> and <code>1</code>, inclusive.</li>
<li><code>dewPoint</code>: The dew point in degrees Fahrenheit (ºF).</li>
<li><code>humidity</code>: The relative humidity, between <code>0</code> and <code>1</code>, inclusive.</li>
<li><code>precipIntensity</code>: The intensity (in inches of liquid water per hour) of precipitation occurring at the given time (in/h)</li>
<li><code>precipType</code>:The type of precipitation occurring at the given time. If defined, this property will have one of the following values: <code>"rain"</code>, <code>"snow"</code>, or <code>"sleet"</code> (which refers to each of freezing rain, ice pellets, and “wintery mix”). (If <code>precipIntensity</code> is zero, then this property will not be defined.</li>
<li><code>pressure</code>: The sea-level air pressure in millibars (mbar or hPa).</li>
<li><code>summary</code>:A human-readable text summary of this data point.</li>
<li><code>temperature</code>:The air temperature in degrees Fahrenheit (ºF).</li>
<li><code>uvIndex</code>: The UV index, between <code>0</code> and <code>11</code>, inclusive.</li>
<li><code>visibility</code>: The average visibility in miles, capped at 10 miles (mi).</li>
<li><code>windBearing</code>: The direction that the wind is coming <em>from</em> in degrees, with true north at 0° and progressing clockwise (degrees).</li>
<li><code>windGust</code>: The wind gust speed in miles per hour (mi/h).</li>
<li><code>windSpeed</code>: The wind speed in miles per hour (mi/h).</li>
</ul>