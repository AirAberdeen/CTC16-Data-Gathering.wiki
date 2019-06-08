All queries will be responded to in the same format as follows:

```JSON
{
   "query":{},
   "errors":[],
   "info":{},
   "data":{}
}
```

# Query
This is a sense check of the query received by the server.

```JSON
{
   "query":{
      "location_id":,
      "lat":,
      "lon":,
      "start_time":,
      "end_time":,
      "period":,
      "smoothing":,
      "space":
   },
}
```

# Errors
This will be blank if there are no errors. If one or more error are detected they will be here:
```JSON
{
   "errors":[
      {"code":, "message":},
      {"code":, "message":}
    ],
}
```

# Info

Info is used to display data about the sensor(s) used for the data

```JSON
{
   "info":[
      {
         "location_id": "3121",
         "P1":{
            "SDS011": "5331"
         },
         "P2": {
            "SDS011": "5331"
         },
         "humidity": {
            "DHT22": "5332"
         },
         "temperature": {
            "DHT22": "5332"
         },
         "latitude": "57.138",
         "longitude": "-2.078"
      },
      {
         "location_id": "8320",
         "P1":{
            "SDS011": "16422"
         },
         "P2": {
            "SDS011": "16422"
         },
         "humidity": {
            "BME280": "16423"
         },
         "temperature": {
            "BME280": "16423"
         },
         "pressure": {
            "BME280": "16423"
         },
         "latitude": "57.138",
         "longitude": "-2.078"
      },
   ]
}
```