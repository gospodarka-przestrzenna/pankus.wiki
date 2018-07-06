[[Back|Home]]

# NetworkGenerator Class

## Functions:

### 1. _addel

```python
	def _addel(self,element,elementrel,net_geometry_to_insert,net_data_to_insert,value=1)
```
function *addel* adds new rows to tables *network_geometry* and *network_properties*,
these new rows contain data on specified segments connecting points in the network

### 2. _normalize

```python
	def _normalize(self,points_with_data)
```

normalization brings numbers of origins and destinations to a fractional forms, new sums of origins and destinations equal 1.

### 3. _insert_points

```python
	def _insert_points(self,points_with_data):
```

function *_insert_points* prepares point data in the dictionary *points_with_data* to be inserted in the *od_geometry* and *od_properties* tables using *import_od_geometry.sql* and *import_od_properties.sql* SQL scripts

```python
	self.transaction('initial/import_od_geometry',od_geometry_to_insert)
	self.transaction('initial/import_od_properties',od_data_to_insert)
```

The construction of *od_properties* table allows to add later new parameters to specific points without creating new columns.

### 4. set of functions allowing to generate networks with specified shapes

Coresponding origins - destinations points are also created.
origins - destinations are set in a way their total sum is 1 for origins and destinations.
Points for abstract network are generated in WSG84 coordinate system starting at point (0,0).
On this level we use globe WSG84 as a Carthesian coordinates system.

1. make_hexhorny_pattern_network, 
![hexhorny](https://preview.ibb.co/mUvJcy/ESCAPE_0_000000468_ACC_T.png)
2. make_trianglehex_pattern_network, 
![trianglehex](https://image.ibb.co/cEs6xy/ESCAPE_0_000000100_ACC_T.png)
3. make_hexdiagonal_pattern_network, 

4. make_hex_pattern_network, 
![hex](https://image.ibb.co/cEs6xy/ESCAPE_0_000000100_ACC_T.png)
5. make_square_pattern_network
![square](https://image.ibb.co/eAth4d/ESCAPE_0_000000100_ACC_T.png)

