## Call current weather data for one location by city name
#### API call
---
```
hostname/api/weather/?city={city name}
```
```
hostname/api/weather/?city={city name},{country code}
```
```
hostname/api/weather?city={city name},{state code},{country code}
```
#### Parameters
---

| | | |
|-|-|-|
| **`city`** | *required* | City name, state code and country code divided by comma, use ISO 3166 country codes. |
| **`units`** | *optional* | Units of measurement. `metric` (Сelsius) and `imperial` (Fahrenheit) units are available. If you do not use the units parameter, standard units will be applied by default - metric.|
| **`lang`** | *optional* | You can use this parameter to get some output data in your language, like weather state description. |

## Weather fields in API response

*If you do not see some of the parameters in your API response it means that these weather phenomena are just not happened for the time of measurement 
for the city or location chosen. Only really measured or calculated data is displayed in API response.*

#### JSON
Example of API response:
<details><summary> http://127.0.0.1:8000/api/weather/?city=Mountain View,US&units=imperial&lang=en</summary>
<p>

```
{
  "coord": {
    "lon": -122.08,
    "lat": 37.39
  },
  "weather": [
    {
      "id": 800,
      "main": "Clear",
      "description": "clear sky",
      "icon": "01d"
    }
  ],
  "base": "stations",
  "main": {
    "temp": 282.55,
    "feels_like": 281.86,
    "temp_min": 280.37,
    "temp_max": 284.26,
    "pressure": 1023,
    "humidity": 100
  },
  "visibility": 16093,
  "wind": {
    "speed": 1.5,
    "deg": 350
  },
  "clouds": {
    "all": 1
  },
  "dt": 1560350645,
  "sys": {
    "type": 1,
    "id": 5122,
    "message": 0.0139,
    "country": "US",
    "sunrise": 1560343627,
    "sunset": 1560396563
  },
  "timezone": -25200,
  "id": 420006353,
  "name": "Mountain View",
  "cod": 200
}  
```

</p>
</details>

#### Fields in API response
---
* `coord`
    * `coord.lon` City geo location, longitude
    * `coord.lat` City geo location, latitude
* `weather`
    * `weather.id` Weather condition id
    * `weather.main` Group of weather parameters (Rain, Snow, Extreme etc.)
    * `weather.description` Weather condition within the group. You can get the output in your language. 
    * `weather.icon` Weather icon id
* `base` Internal parameter
* `main`
    * `main.temp` Temperature. Metric: Celsius (Default), Imperial: Fahrenheit.
    * `main.feels_like` Temperature. This temperature parameter accounts for the human perception of weather. Unit Default: Metric: Celsius, Imperial: Fahrenheit.
    * `main.pressure` Atmospheric pressure (on the sea level, if there is no sea_level or grnd_level data), hPa
    * `main.humidity` Humidity, %
    * `main.temp_min` Minimum temperature at the moment. This is minimal currently observed temperature (within large megalopolises and urban areas). Unit Default: Metric: Celsius, Imperial: Fahrenheit.
    * `main.temp_max` Maximum temperature at the moment. This is maximal currently observed temperature (within large megalopolises and urban areas). Unit Default: Metric: Celsius, Imperial: Fahrenheit.
    * `main.sea_level` Atmospheric pressure on the sea level, hPa
    * `main.grnd_level` Atmospheric pressure on the ground level, hPa
* `wind`
    * `wind.speed` Wind speed. Unit Default: meter/sec, Metric: meter/sec, Imperial: miles/hour.
    * `wind.deg` Wind direction, degrees (meteorological)
    * `wind.gust` Wind gust. Unit Default: meter/sec, Metric: meter/sec, Imperial: miles/hour
* `clouds`
    * `clouds.all` Cloudiness, %
* `rain`
    * `rain.1h` Rain volume for the last 1 hour, mm
    * `rain.3h` Rain volume for the last 3 hours, mm
* `snow`
    * `snow.1h` Snow volume for the last 1 hour, mm
    * `snow.3h` Snow volume for the last 3 hours, mm
* `dt` Time of data calculation, unix, UTC
* `sys`
    * `sys.type` Internal parameter
    * `sys.id` Internal parameter
    * `sys.message` Internal parameter
    * `sys.country` Country code (GB, JP etc.)
    * `sys.sunrise` Sunrise time, unix, UTC
    * `sys.sunset` Sunset time, unix, UTC
* `timezone` Shift in seconds from UTC
* `id` City ID
* `name` City name
* `cod` Internal parameter