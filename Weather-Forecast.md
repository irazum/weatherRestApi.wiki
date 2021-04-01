## 5 day weather forecast data for one location by city name
#### API call
---
```
hostname/api/forecast?city={city name}
```
```
hostname/api/forecast?city={city name},{country code}
```
```
hostname/api/forecast?city={city name},{state code},{country code}
```
#### Parameters
---

| | | |
|-|-|-|
| **`city`** | *required* | City name, state code and country code divided by comma, use ISO 3166 country codes. |
| **`units`** | *optional* | Units of measurement. `metric` (Сelsius) and `imperial` (Fahrenheit) units are available. If you do not use the units parameter, standard units will be applied by default.|
| **`lang`** | *optional* | You can use this parameter to get some output data in your language, like weather state description. |
| **`cnt`** | *optional* | A number of timestamps, which will be returned in the API response. |

## Weather fields in API response

*If you do not see some of the parameters in your API response it means that these weather phenomena are just not happened for the time of measurement 
for the city or location chosen. Only really measured or calculated data is displayed in API response.*

#### JSON
Example of API response
<details><summary> http://127.0.0.1:8000/api/weather/?city=London,GB&units=imperial&lang=en </summary>
<p>

```
{
  "cod": "200",
  "message": 0,
  "cnt": 40,
  "list": [
    {
      "dt": 1596564000,
      "main": {
        "temp": 293.55,
        "feels_like": 293.13,
        "temp_min": 293.55,
        "temp_max": 294.05,
        "pressure": 1013,
        "sea_level": 1013,
        "grnd_level": 976,
        "humidity": 84,
        "temp_kf": -0.5
      },
      "weather": [
        {
          "id": 500,
          "main": "Rain",
          "description": "light rain",
          "icon": "10d"
        }
      ],
      "clouds": {
        "all": 38
      },
      "wind": {
        "speed": 4.35,
        "deg": 309
      },
      "visibility": 10000,
      "pop": 0.49,
      "rain": {
        "3h": 0.53
      },
      "sys": {
        "pod": "d"
      },
      "dt_txt": "2020-08-04 18:00:00"
    },

    ...

"city": {
    "id": 2643743,
    "name": "London",
    "coord": {
      "lat": 51.5073,
      "lon": -0.1277
    },
    "country": "GB",
    "timezone": 0,
    "sunrise": 1578384285,
    "sunset": 1578413272
  }
}
```

</p>
</details>

#### Fields in API response
---
* `cod` Internal parameter
* `message` Internal parameter
* `cntA` number of timestamps returned in the API response
* `list`
    * `list.dt` Time of data forecasted, unix, UTC
    * `list.main`
        * `list.main.temp` Temperature. Unit Default: Metric: Celsius, Imperial: Fahrenheit.
        * `list.main.feels_like` This temperature parameter accounts for the human perception of weather. Unit Default: Metric: Celsius, Imperial: Fahrenheit.
        * `list.main.temp_min` Minimum temperature at the moment of calculation. This is minimal forecasted temperature (within large megalopolises and urban areas), use this parameter optionally. Unit Default: Metric: Celsius, Imperial: Fahrenheit.
        * `list.main.temp_max` Maximum temperature at the moment of calculation. This is maximal forecasted temperature (within large megalopolises and urban areas), use this parameter optionally. Unit Default: Metric: Celsius, Imperial: Fahrenheit.
        * `list.main.pressure` Atmospheric pressure on the sea level by default, hPa
        * `list.main.sea_level` Atmospheric pressure on the sea level, hPa
        * `list.main.grnd_level` Atmospheric pressure on the ground level, hPa
        * `list.main.humidity` Humidity, %
        * `list.main.temp_kf` Internal parameter
    * `list.weather`
        * `list.weather.id Weather` condition id
        * `list.weather.main` Group of weather parameters (Rain, Snow, Extreme etc.)
        * `list.weather.description` Weather condition within the group. You can get the output in your language.
        * `list.weather.icon` Weather icon id
    * `list.clouds`
        * `list.clouds.all` Cloudiness, %
    * `list.wind`
        * `list.wind.speed` Wind speed. Unit Default: meter/sec, Metric: meter/sec, Imperial: miles/hour.
        * `list.wind.deg` Wind direction, degrees (meteorological)
    * `list.visibility` Average visibility, metres
    * `list.pop` Probability of precipitation
    * `list.rain`
        * `list.rain.3h` Rain volume for last 3 hours, mm
    * `list.snow`
        * `list.rain.3h` list.snow.3h Snow volume for last 3 hours
    * `list.sys`
        * `list.sys.pod` Part of the day (n - night, d - day)
    * `list.dt_txt Time` of data forecasted, ISO, UTC
city
    * `city.id` City ID
    * `city.name` City name
    * `city.coord`
        * `list.sys.pod` city.coord.lat City geo location, latitude
        * `city.coord.lon` City geo location, longitude
    * `city.country Country` code (GB, JP etc.)
    * `city.timezone` Shift in seconds from UTC