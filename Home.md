Welcome to the CTC16-Data-Gathering wiki!

This project pulls data from Luftdaten to a server. 

The server can be queried using our API.

# API v2

## Building a Query

### Live data

If you know the sensor **location_id** (from luftdaten) use:

`server_address/api/v2/?location_id=___`


If you want the nearest sensor to a **lat**/**lon** use:

`server_address/api/v2/?lat=___&lon___`

_If **lat/lon** and **location_id** are both given then the **location_id** overrides the lat/lon:_

`server_address/api/v2/?location_id=___&lat=___&lon___` => `server_address/api/v2/?id=___`


If you want average values for all sensors within a **radius** (in meters) around a lat/lon use:

`server_address/api/v2/?lat=___&lon=___&radius=___`

_Averages are currently calculated as a simple mean of all sensors within the radius over a minute, unless another time period is given. In future this is likely to be improved._

_If **location_id** is given then the lat/lon of that sensor is used instead_

`server_address/api/v2/?location_id=___&radius=___`

If you want the live data to be smoothed see **Smoothing Data** section below

### Historic Data

If you want data over a time period use **start_time** and **end_time**. These can be given as Unix UTC time `1560021881` or as an ISO 8601 timestamp `2019-06-08T19:24:41+00:00` (start_time should be earlier (older) than end_time):

`server_address/api/v2/?=___&start_time=___&end_time=___`

`server_address/api/v2/?lat=___&lon=___&start_time=___&end_time=___`

It is also possible to specify a **start_time** and a period following the start time. Or an **end_time** and a preceding **period**. Period should be expressed in seconds (as per Unix Time):

`server_address/api/v2/?location_id=___&start_time=___&period=___`

`server_address/api/v2/?location_id=___&end_time=___&period=___`

_It is planned that ISO 8601 should also be supported in future `P1Y2M10DT2H30M`_

_If start_time, end_time and period are all given and then period is ignored :_

`server_address/api/v2/?location_id=___&start_time=___&end_time=___&period=___` => `server_address/api/v2/?location_id=___&start_time=___&end_time=___`

### Smoothed Data

If you want data to be smoothed (averaged) over time add an **smoothing** window period (minutes). If used for live data (no start_time or end_time) then the data is smoothed over time leading up to the live reading, with the live reading being the most recent reading:

`server_address/api/v2/?location_id=___&smoothing=____`

`server_address/api/v2/?location_id=___&start_time=___&end_time=___&smoothing=____`

`server_address/api/v2/?lat=___&lon=___&start_time=___&end_time=___&smoothing=____`

`server_address/api/v2/?lat=___&lon=___&start_time=___&end_time=___&radius=____&smoothing=____`

_Averages are currently calculated as a simple rolling mean. This means you will still get the same number of samples, just smoothed._


If you want readings spaced at a give time period use **space** (minutes)

`server_address/api/v2/?location_id=___&start_time=___&end_time=___&smoothing=____&space=___`

`server_address/api/v2/?lat=___&lon=___&start_time=___&end_time=___&smoothing=____&space=___`

`server_address/api/v2/?lat=___&lon=___&start_time___&end_time=___&radius=____&smoothing=____&space=___`

_If **space** is specified without a **smoothing**  then it is assumed to equal space_

`server_address/api/v2/?location_id=___&start_time=___&end_time=___&space=10` => `server_address/api/v2/?location_id=___&start_time=___&end_time=___&smoothing=10&space=10`

_If **space** is specified without **start_time** or **end_time** then it is ignored_

`server_address/api/v2/?location_id=___&smoothing=____&space=___` => `server_address/api/v2/?location_id=___&smoothing=____`

