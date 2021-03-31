## Call current weather data for one location by city name
#### API call
---
```
api.openweathermap.org/data/2.5/weather?q={city name}&appid={API key}
```
```
api.openweathermap.org/data/2.5/weather?q={city name},{state code},{country code}&appid={API key}
```
#### Parameters
---

| | | |
|-|-|-|
| **`city`** | *required* | City name, state code and country code divided by comma, use ISO 3166 country codes. |
| `units` | *optional* | Units of measurement. `metric` (Сelsius) and `imperial` (Fahrenheit) units are available. If you do not use the units parameter, standard units will be applied by default.|
| **`lang`** | *optional* | You can use this parameter to get some output data in your language, like weather state description. |
