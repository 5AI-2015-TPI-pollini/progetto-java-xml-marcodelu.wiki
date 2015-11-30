# DeluWeather - Wiki
***
## Technologies
* **HTTP**: request and retrieve data
* **XLM**: type of response data
* **XPath**: extract information from XML document
* **JavaFX**: create Graphic User Interface
* **Google Geocode**: address coordinate
* **OpenWeatherMap**: retrieve weather information

## The software
The software uses http request for retrieving data, in particular it uses Google Maps Api (Google Geocode) for retrieving coordinate and Open Weather Api for weather informations. All the data is in XML format and interpreted using XPath.
### Google Geocode
Users can insert data in this format:
* Street
* City
* Point of interest (Airports, Museum)
If there aren't results, DeluWeather will throw an exception warning the users and then asking for another input.

### Open Weather 
The software shows these weather proprieties:
* Actual Temperature (°c)
* Humidity (%)
* Pressure (hPa)
* Short description (ex: sunny, windy, rainy)

## User interface
DeluWeather run with a Graphic interface based on JavaFX developed using _SceneBuilder_ an open source software made by [Gluon](http://gluonhq.com/open-source/scene-builder/)

## Configuration
The application uses two configuration files.
The first one _proxy.config_ is used for storing proxy's settings, in particular:
* Proxy Address
* Proxy Port
* Username
* Password

The second one _weather.config_ is used for storing a private key, needed to query informations from OpenWeather service. You can ask for your key [here](http://home.openweathermap.org/users/sign_up)