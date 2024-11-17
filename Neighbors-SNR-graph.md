There is a neighbors signal strength graph which can be found on the main node info page under the `Neighbors` tab.  Clicking the preview image will expand the graph to full page.  The direct URL for this graph is either **`/graph/snr/<node>`** or **`/graph/neighbors2/<node>`**.  

The graph supports adding a number of query parameters to adjust it's output:

* `tx`: Switches the graph from displaying the signal strength of received packets to the signal strength of transmitted packets.  In other words, from how well you hear other nodes to how well other nodes hear you.
* `days=N`: Adjusts the time range the graph should be drawn over.  When omitted, the graph will be over the last 7 days.
* `resolution=N`: Data points are averaged into windows that are this number of hours long, to avoid a very noisy graph.  The default is to auto-adjust the parameter based on the time range being graphed (`days`, above) such that there are around 500 windows over the entire graph.  Setting this smaller values increases the resolution, and 0 will result in every data point being faithfully drawn with no averaging.