**`/api/v1/<region>/node/<node_id>/snr`**  
**`/api/v1/node/<node_id>/snr`**  

Returns a report of the most recent SNR and RSSI values between this node and it's peers.  This is limited to data gathered from `NeighborInfo` packets and from the packet logs reported directly via MQTT connected nodes.  `NeighborInfo` packets report only SNR while MQTT logs contain both SNR and RSSI.

### Example
[https://meshview.rouvier.org/api/v1/node/2733365672/snr](https://meshview.rouvier.org/api/v1/node/2733365672/snr)
```json
{
    "1129836708": {
        "rx": { "rssi": -79, "snr": 8.25, "timestamp": 1731732038.0 },
        "tx": { "rssi": -77, "snr": 6.5,  "timestamp": 1731731880.0 }
    },
    "2660816284": {
        "rx": { "snr": -7.75, "timestamp": 1731793859.0 },
        "tx": { "snr": -16.0, "timestamp": 1731796326.0 }
    }
}
```

Each remote node is in it's own json object identified by the node's id `1129836708` and `2660816284` in the above example.  For each node, any combination of `rx` and `tx` may appear.  `rx` indicates the signal strength when receiving from the node in question while `tx` indicates how strong the remote node is hearing transmissions.  In the above example, the queried node is hearing `1129836708` with a snr of 8.25 and `1129836708` is hearing the queried node with an snr of `6.5`.

### Path arguments

* `node`: Node id to query, `2733365672` for example
* `region`: Name of the region to query, only `sfbay` is valid as of today.

### Query arguments

* `hours=N`: Number of hours of history to count packets over.  Defaults to `24`.  May be a floating point number, such as `0.5` to look back over the last 30 minutes
* `csv`: When specified, returns a CSV file instead of JSON.
* `html`: When specified, returns a HTML table instead of JSON.
* `names`: Causes the output to be annotated with a `peer` object containing the name of nodes, for example:   
```json
"2733366428": {
    "peer": { "name_long": "PE1PUY-P125", "name_short": "P125" },
    "tx": { "snr": -17.25, "timestamp": 1731796326.0 }
},
```