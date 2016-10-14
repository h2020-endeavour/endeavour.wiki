Ideas for the monitoring API
============================

Monitoring flows
----------------

The API might have a mechanism to allow the user to insert a specific flow to perform fine grained monitoring with OpenFlow. It means there should be some way to specify the fields a participant or an operator might be interest to monitor besides the current flows installed for the iSDX/Umbrella pipeline.

-	Flow table usage is important.

	-	Currently table 0 is reserved for monitoring flows. How to make efficient usage of the flows tables without overwhelming the capacity?

	-	The **flow idle and hard timeout** can be used to perform eventual monitoring, not compromising space of the flow tables.

Flow cookies
------------

It is not easy to understand the flows of the iSDX pipeline. Flow cookies are used for identification, however it seems there is not a rational way to allocate the value of the cookie right now.

Based on the need to monitor flows:

-	**Elaborate a strategy to distribute flow cookies.**

	-	How to combine participant information and flows semantic in a cookie?
	-	Which flows should be aggregated into the same cookie value?

<br>

-	**Create tags/labels to identify a cookie/flows.**

	-	It is much easier to remember "umbrella" for the Umbrella flows rather than 0x666.

Statistics
----------

To develop an API to query statistics it is important to know which kind of information can be obtained. The database contains per flow and port information:

```
flow_byte_count - total bytes matched by a flow
flow_packet_count - Total packets matched by a flow
port_bytes_in - total bytes received by a port
port_bytes_out - total bytes sent through a port
port_dropped_in - number of packet received dropped
port_dropped_out - number of packets to be sent dropped out
port_errors_in - number of errors in received packet in a port
port_packets_in - number of packets received by a port
port_packets_out - number of packets sent through a port
port_state_reason - Changes to port state
```

The [InfluxDB](https://www.influxdata.com/) has a [querying language](https://docs.influxdata.com/influxdb/v1.0/query_language/data_exploration/) similar to SQL. The API should create function wrappers for the queries.

Some examples:

-	To get the rate of general ARP traffic a possible query could be:

```
SELECT non_negative_derivative(sum("value"), 10s) FROM "flow_packet_count" WHERE "eth_type" = '2054' AND WHERE time > now() - 1d GROUP BY time(10s) fill(null)
```

```py
# This (poor) example is just to give an idea. It needs to be easy, so
# we need to allow high level names such as IP, ARP, TCP to be passed as arguments, being the
# library responsible for the translation.
def get_rate(protocol, change_rate, time_interval):
    return "SELECT non_negative_derivative(sum(\"value\"), %ss) FROM \"flow_packet_count\" WHERE \"eth_type\" = \'%s\' AND WHERE time > now() - 1d GROUP BY time(%ss) fill(null)" % (protocol, change_rate, time_interval)
```

Use Cases
---------

For the initial implementation, focus can be given to the statistics required by the use cases.

-	**Blackholing**

	-	We need the rate of packets and bytes per flows. That said, the library will need to have implemented functions/methods/classes that return/make general queries to monitor the rate of change of determined flow fields.

-	**Inbound/Outbound Traffic Engineering**

	-	In this case, we need to monitor specifically monitor the policies configured for the participants of the iSDX fabric.

-	**Broadcast Prevention**

	-	Monitor the incidence of broadcast traffic in the fabric. The functions should get the incidence of broadcast traffic in the fabric.