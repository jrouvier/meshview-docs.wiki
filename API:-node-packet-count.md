# Node packet count

**`/api/v1/<region>/node/<node>/packet_count`**  
**`/api/v1/node/<node>/packet_count`**  
**`/node_stats/<node>`** (deprecated)  

Returns a count of packets sent to or from on the specified node.

### Example
[https://meshview.rouvier.org/api/v1/node/444360770/packet_count](https://meshview.rouvier.org/api/v1/node/444360770/packet_count)
```json
{
    "Nodeinfo": 41,
    "Position": 18,
    "Routing": 3,
    "Telemetry": 7,
    "Text": 1,
    "Traceroute": 2
}
```

### Path arguments

* `node`: Required.  The node id to count packets to and from, such as `444360770`.
* `region`: Optional.  Name of the region to query, only `sfbay` is valid as of today.

### Query arguments

* `hours`: Optional.  Number of hours of history to count packets over.  Defaults to `24`.  May be a floating point number, such as `0.5` to look back over the last 30 minutes
* `channel`: Optional.  Only count packets on a specific channel.
* `from`: Optional.  Only count packets from a specific node.  May be a node id or the special value `self` to count packets emitted from this node.
* `to`: Optional.  Only count packets addressed to a specific node.  May be a node id or the special value `^all` to count broadcast packets.