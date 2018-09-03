[[Back to Homepage|Home]]

# Code overview

## Requirements

1. Python3 environment and interpreteur
2. `numpy` package
3. `progressbar2` package

## Classes:

### [[Analysis|Analysis]]

Analysis Class is responsible for calculating quantity of objects in sources and saving this solution.

### [[Importer|Importer]]

Importer Class is responsible for importing data written in GeoJSON format into the taurus model.

### [[Taurus|Taurus]]

Taurus Class

### [[NetworkGenerator|NetworkGenerator]]

NetworkGenerator Class allows the user to create geometric network with specified characteristics which can be used to run simulations when real dataset written in GeoJSON format is not given.

### [[Route|Route]]

Route Class creates connections and distances betweeen points using network geometry and points data.

### [[Path|Path]]



### MST

MST Class is responsible for creating minimum spanning tree based on the analysed network

### [[InterveningOpportunities|InterveningOpportunities]]

InterveningOpportunities Class is responsible for preparing network environment for running motion exchange and for the motion exchange process itself.

### [[SQLiteDatabase|SQLiteDatabase]]

SQLiteDatabase Class contains set of functions allowing user to easily operate on SQL database files.

### [[TaurusLeaf|TaurusLeaf]]

### utils
Utils Class contains set of functions introducing progressbar functionality to the pankus environment 

