[[Back|Tables overview]]

*connection* table contains data on connections between pairs of points in the network and their weigh

*connection* table is written by the *insert_connection.sql* script which selects pairs of points from *network_geometry* table and weight of the connection between these points from *network_parameters* table.

*connection* table is used in the *distance* function in the *route* python script to create distances between points.

| start_id | end_id | weight |
|----------|--------|--------|
|          |        |        |