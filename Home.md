Welcome to the CTC16-Data-Gathering wiki!

This project pulls data from Luftdaten to a server. 

The server can be queried using our API.
# API v1
## Building a Query
### Live data

If you know the sensor location id (luftdaten) use:

`server_address/api/v1/?id=___`

If you want the nearest sensor to a lat/lon use:

`server_address/api/v1/?lat=___&lon___`

If you want average values for a radius (in meters) around a lat/lon use:

`server_address/api/v1/?lat=___&lon=___&radius=___`

_Averages are currently calculated as a simple mean of all sensors within the radius over a minute, unless another time period is given_

### Historic Data

If you want data over a time period at full time resolution use:

`server_address/api/v1/?id=___&start_time=__&end_time=___&average_period____`

`server_address/api/v1/?lat=___&lon=___&start_time=__&end_time=___&average_period____`


If you want data to be average over time add an averaging period (minutes):

`server_address/api/v1/?lat=___&lon=___&start_time=__&end_time=___&average_period____`

