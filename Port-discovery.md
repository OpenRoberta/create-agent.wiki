In order to discover a port you should make GET requests to the `/info` endpoint on the possible ports, until you get a reply:
```
$ curl http://localhost:8990/info
curl: (7) Failed to connect to localhost port 8990: Connection refused
$ curl http://localhost:8991/info
...
$ curl http://localhost:8992/info
{"http":"http://localhost:8992","https":"https://localhost:8991","version":"1.0.36","ws":"ws://localhost:8992","wss":"wss://localhost:8991"}
```
The reply will contain a json with info about the version and the http and https endpoints to use