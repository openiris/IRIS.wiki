### OFMTopologyManager REST API list

#### Topology callback update callback register/deregister

API: `/wm/topology/callback/{op}/{url}`

For `op`, `add` and `del` is possible. For `url`, you can input a string starts with `http:`. When `add` is specified, a callback URL is registered to the IRIS system. On topology change is detected, the HTTP `GET` is sent to the URL. Thus, on receiving the request, the REST application can initiate the topology polling. 

If you specify `del` for `op`, you can remove the callback URL from the IRIS system. 

RESULT: `ok` is everything is fine. Otherwise, error message is received. 

#### get switch cluster 

API: `/wm/topology/switchclusters/json`

Result:
```
{
  00:00:00:00:00:00:00:01: [
    "00:00:00:00:00:00:00:01",
    "00:00:00:00:00:00:00:02",
    "00:00:00:00:00:00:00:03",
    "00:00:00:00:00:00:00:15",
    "00:00:00:00:00:00:00:0b"
  ]
}
```