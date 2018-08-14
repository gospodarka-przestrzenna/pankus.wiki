[[Back|Code]]

# Route Class

## Parameters:

* `weight name` - default *'weight'*
* `throughput name` - default *'throughput'*

## Fuctions:

### 1. generate_connections

```python
	def generate_connections(self):
```

*generate_connections* function creates connections between pairs of points using network geometry and points data.
Each connection is expressed as a set of data - start id, end id and weight.
To do so *create_connection* and *insert_connection* SQL scripts are used.
Results are written in the *connection* table

```python
	self.do('route/create_connection')
	self.do('route/insert_connection',{
	'weight_name':self.weight_name
	})
```

### 2. distance_air_lines

```python
	def distance_air_lines(self,distance_type="geom"):
```

*distance_air_lines* function allows to specify air line distances in the network. It requires specifying *distance_type* argument which value can be either *geom* for geometrical distance or *vincenty* for WGS 84 with distance from vincenty algorithm.

### 3. distance

```python
	def distance(self):
```

*distance* function creates distances meant as routes between pairs of origin-destination points built from available connections.
Distances are expressed as a set od following data: *start_id*, *end_id*, *weight*, *successor_id* and *predecessor_id*.
Successor id and predecessor id  data allows to tie together distances which are parts of other distances.

Distance data is written in the script using *import_distances* SQL script

```python
	self.transaction('route/import_distance',new_distances)
```
