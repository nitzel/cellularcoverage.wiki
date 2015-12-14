# Routes and API
## Frontend
    GET  /            -> /map
    GET  /map         -> Standard page with the map
    GET  /about       -> Info about the project, githup page & links to presentations
    GET  /test        -> The speedtest
    POST /measurement -> Speedtest submits data via this route
    
## Developer API
    GET  /api/average?lon=_&lat=_                       -> Get average quality of the rectangle around lon/lat
    GET  /api/measurments?area=_&timeStart=_&timeEnd=_  -> Get all measurments within area in [timeStart,timeEnd]
    POST /api/addmeasurement                            -> like /mesurement, but with more security checks

## Geoserver API
The Geoserver API is accessible via `map.mringelborn.com:8080/geoserver/` to use our map in combination with others. [Find out more.](http://docs.geoserver.org/stable/en/user/rest/api/services.html)

```javascript
"Cellular Coverage" : L.tileLayer.wms(
	"http://map.mringelborn.com:8080/geoserver/wms", 
	{
		layers: 'test:testone', // replace with workspace:layername
		format: 'image/png',
		transparent: true,
		version: '1.1.0',
		opacity: 0.5, // change as you like
	}
),
```
