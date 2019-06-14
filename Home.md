Welcome to the CTC16-Data-Gathering wiki!

This project pulls data from Luftdaten to a server. 

**(SERVER NOT CURRENTLY RUNNING, plan to move to AWS service)** _The server can be found here `api.aberdeenspaceport.com/api/v2/data?` which redirects to `http://35.232.37.2` which is a GoogleCloud server that was spun up last night._

**Aberdeen Spaceport are proud to support AirAberdeen**

Example:

`http://api.aberdeenspaceport.com/api/v2/data?lat=56.964&lon=-2.212&start_time=2019-05-05T10:00:00&end_time=2019-05-25T11:00:00`

The server can be queried using our API, see [[Building a Query]]

The server will respond as described in [[API Response]]