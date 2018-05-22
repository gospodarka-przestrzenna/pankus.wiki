[[Back|Home]]

# Importer

## Functions:

### 1. import_network_geojson

```python
	import_network_geojson(self,make_two_side=False)
```

*import_network_geojson* function is responsible for transfering network data written in GeoJSON format into the taurus model. It requires specifying *make_two_side* argument value (Boolean type). 
*import_network_geojson* writes dictionaries *geometry_to_insert* and *data_to_insert* with network data then writes tables *network_geometry* and *network_properties* with dictionaries content using *import_network_geometry.sql* and *import_network_properties.sql* SQL scripts

import_network_geometry.sql:

```sql
INSERT INTO network_geometry VALUES (
    :start,
    :end,
    :linestring
)
```

import_network_properties.sql:

```sql
INSERT INTO network_properties VALUES (
    :start,
    :end,
    :name,
    :value
)
```
 
### 2. import_sd_geojson

```python
	import_sd_geojson(self):
```

*import_sd_geojson* function is responsible for transfering source-destination points data written in GeoJSON format into the taurus model.
*import_sd_geojson* writes dictionaries *geometry_to_insert* and *data_to_insert* with network data then writes tables *sd_geometry* and *sd_properties* with dictionaries content using *import_sd_geometry* and *import_sd_properties* SQL scripts

import_sd_geometry.sql:

```sql
INSERT INTO sd_geometry VALUES (
    :sd_id,
    :point
)
```

import_sd.sql:

```sql
INSERT INTO sd_properties VALUES (
    :sd_id,
    :name,
    :value
)
```

### 3. point_from_network_sd

```python
	point_from_network_sd(self)
```

*point_from_network* operates two SQL scripts - *create_point.sql* and *insert_point.sql* - writing table *points* using points data extracted from GeoJSON format.

*create_point.sql* creates *point* table, containing data on point coordinates, its id and eventually its sd id if the point is a source-destination point

```sql
DROP TABLE IF EXISTS point;
CREATE TABLE point (
    point TEXT,
    id INTEGER PRIMARY KEY,
    sd_id INTEGER
);
CREATE INDEX IF NOT EXISTS point_id_idx ON point (id);
CREATE INDEX IF NOT EXISTS point_sd_id_idx ON point (sd_id);
```

*insert_point.sql* writes table *point*, *network_geometry* and *sd_geometry* tables are used

```sql
DELETE FROM point;
INSERT INTO point (point,sd_id)
    SELECT
        network_geometry.start AS point,
        sd_geometry.sd_id AS sd_id
    FROM
        network_geometry LEFT OUTER JOIN
        sd_geometry ON network_geometry.start=sd_geometry.point
    UNION
    SELECT
        network_geometry.end AS point,
        sd_geometry.sd_id AS sd_id
    FROM
        network_geometry LEFT OUTER JOIN
        sd_geometry ON network_geometry.end=sd_geometry.point;

UPDATE point SET id=(oid-1);
```

### 4. point_from_sd

```python
	point_from_sd(self)
```

*point_from_sd* operates two SQL scripts - *create_point.sql* and *insert_point_from_sd.sql* - writing table *points* using source-destiantion points data extracted from GeoJSON format.

*insert_point_from_sd.sql* selects coordinates and id of a source-destination point from *sd_geometry* table and writes it in the *point* table

```sql
DELETE FROM point;
INSERT INTO point (point,sd_id)
    SELECT
        sd_geometry.point AS point,
        sd_geometry.sd_id AS sd_id
    FROM
        sd_geometry;

UPDATE point SET id=(oid-1);
```

