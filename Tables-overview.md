[[Back|Home]]

# Tables overview

## Input tables

### [[model parameters|model parameters table]] 
Table contains data on model parameters.

### [[network geometry|network geometry table]]
Table contains data on geometry of used network and its description.

### [[network properties|network properties table]]
Table contains data on properties of the network segments. *network_properties* table is used to specify connections in the network.

### [[od geometry|od geometry table]]
Table contains data on origin-destination points related to the network described in the *od_geometry* table. 

### [[od properties|od properties table]]
Table contains data on properties of origin-destination points related to the network described in the *od_geometry* table. *od_properties* table is used to specify connections in the network.

### [[point|point table]] 
Table contains data on points in the network

### [[areas|areas_table]] 
Table contains all available input information about modeled extent. Usually that means some division of space (polygons). Each row contains geometry along with data or at least commonly used identifier.

### [[locations|locations_table]]
Table contains simplification of area as using areas would be unpractical. That usually means using points (centroid) geometry instead of polygons. With the same data as in areas table.

### [[network|network_table]]
Table contains network within modeled extent. Network might be necessery for distances computation or as a reference for transportation studies. 

### [[connection|connection table]]
Table contains connections between specified locations in the network. Connections are used to create distances between locations in the network.

### [[distance|distance table]]
Table contains distances between locations or in particular between locations and each point in the network.
Each distance is expressed as a set of connections.

## Models specific tables

### [[origins destinations|origins_destinations_tablel]]
Table stores basic information on origins// of contact and destination// of contact. Data in this table must be suitable for contact distribution model// to process. 

### [[rings|rings table]]
Table contains information about perception of destination in rings// for origins   

### [[rings total|rings total table]]
Table contains total locations in ring destinations for origin. This table is mostly neccesary for intervening opportunities model

### [[motion exchange|motion exchange table]]
Table contains data on results of motion exchange expressed as amounts of objects transported between pairs of points.

### [[motion exchange fraction|motion exchange fraction table]]
Table contains data on results of motion exchange expressed as fractions of objects transported between pairs of points.


 [[Back|Home]]
