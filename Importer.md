[[Back|Home]]

# Importer

## Functions:

### 1. import_network_geojson

```python
	import_network_geojson(self,make_two_side=False)
```

*import_network_geojson* function is responsible for transfering network data written in GeoJSON format into the taurus model. It requires specifying *make_two_side* argument value (Boolean type). 
*import_network_geojson* writes dictionaries *geometry_to_insert* and *data_to_insert* with network data then writes tables *network_geometry* and *network_properties* with dictionaries content using *import_network_geometry.sql* and *import_network_properties.sql* SQL scripts

```python
	self.transaction('initial/import_network_geometry',geometry_to_insert)
	self.transaction('initial/import_network_properties',data_to_insert)
```
 
### 2. import_sd_geojson

```python
	import_sd_geojson(self):
```

*import_sd_geojson* function is responsible for transfering source-destination points data written in GeoJSON format into the taurus model.
*import_sd_geojson* writes dictionaries *geometry_to_insert* and *data_to_insert* with network data then writes tables *sd_geometry* and *sd_properties* with dictionaries content using *import_sd_geometry* and *import_sd_properties* SQL scripts

```python
	self.transaction('initial/import_sd_geometry',geometry_to_insert)
	self.transaction('initial/import_sd_properties',data_to_insert)
```

### 3. point_from_network_sd

```python
	point_from_network_sd(self)
```

*point_from_network* operates two SQL scripts - *create_point.sql* and *insert_point.sql* - writing table *points* using points data extracted from GeoJSON format.

```python
	def point_from_network_sd(self):
	self.do('initial/create_point')
	self.do('initial/insert_point')
```

### 4. point_from_sd

```python
	point_from_sd(self)
```

*point_from_sd* operates two SQL scripts - *create_point.sql* and *insert_point_from_sd.sql* - writing table *points* using source-destiantion points data extracted from GeoJSON format.

```python
	def point_from_network_sd(self):
	self.do('initial/create_point')
	self.do('initial/insert_point_from_sd')
```

