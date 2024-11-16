
# Channel packet count

**`/api/v1/<region>/channel/<channel>/packet_count`**  
**`/api/v1/channel/<channel>/packet_count`**  
**`/channel_stats/<channel>`** (deprecated)  

Returns a count of packets seen on the specified channel.

### Example
[https://meshview.rouvier.org/api/v1/channel/LongFast/packet_count](https://meshview.rouvier.org/api/v1/channel/LongFast/packet_count)
```json
{
    "Admin": 1,
    "Neighbor": 2706,
    "Nodeinfo": 11105,
    "Pax Counter": 103,
    "Position": 3903,
    "Range Test": 57,
    "Routing": 1037,
    "Store & Fwd": 2,
    "Telemetry": 5789,
    "Text": 38,
    "Traceroute": 55
}
```

### Path arguments

* `channel`: Required.  Name of the the channel to collect stats about, such as `LongFast`.
* `region`: Optional.  Name of the region to query, only `sfbay` is valid as of today.

### Query arguments

* `hours`: Optional.  Number of hours of history to count packets over.  Defaults to `24`.  May be a floating point number, such as `0.5` to look back over the last 30 minutes
* `node`: Optional.  If specified, only counts packets to or from a specific node.