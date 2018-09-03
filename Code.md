[[Back to Homepage|Home]]

# Code overview

## Requirements

1. Python3 environment and interpreteur
2. `numpy` package
3. `progressbar2` package

## Classes:

### [[Analysis overview|Analysis]]
#### [[Analysis use cases|]]

Analysis Class is responsible for calculating quantity of objects in sources and saving this solution.

### [[Importer overview|Importer]]
#### [[Importer use cases|]]

Importer Class is responsible for importing data written in GeoJSON format into the taurus model.

### [[Taurus overview|Taurus]]
#### [[Taurus use cases|]]

Taurus Class

### [[NetworkGenerator overview|NetworkGenerator]]
#### [[NetworkGenerator use cases|]]

NetworkGenerator Class allows the user to create geometric network with specified characteristics which can be used to run simulations when real dataset written in GeoJSON format is not given.

### [[Route overview|Route]]
#### [[Route use cases|]]

Route Class creates connections and distances betweeen points using network geometry and points data.

### [[Path overview|Path]]
#### [[Path use cases|]]


### MST

MST Class is responsible for creating minimum spanning tree based on the analysed network

### [[InterveningOpportunities overview|InterveningOpportunities]]
#### [[InterveningOpportunities use cases|IO_UC]]

InterveningOpportunities Class is responsible for preparing network environment for running motion exchange and for the motion exchange process itself.

### [[SQLiteDatabase overview|SQLiteDatabase]]
#### [[SQLiteDatabase use cases|]]

SQLiteDatabase Class contains set of functions allowing user to easily operate on SQL database files.

### [[TaurusLeaf overview|TaurusLeaf]]
#### [[TaurusLeaf use cases|]]

### utils
Utils Class contains set of functions introducing progressbar functionality to the pankus environment 

