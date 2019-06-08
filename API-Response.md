All queries will be responded to in the same format as follows:

```JSON
{
   "query":{},
   "errors":{},
   "info":{},
   "data":{}
}
```

# Query
This is a sense check of the query received by the server.
```JSON
{
   "query":{
      "id":,
      "lat":,
      "lon":,
      "start_time":,
      "end_time":,
      "period":
   },
}
```

# Error
This will be blank if there are no errors with the query. If one or more error are detected they will be here:
```JSON
{
   "errors":{
      [
         {"code":, "message":},
         {"code":, "message":}
       ]
   },
}
```
