[[Back|Home]]

# Importer

## Parameters:

* network filename - default *'net.geojson'*
* sd filename - default *'sd.geojson'*
* sd id name - default *'sd_id'*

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

### 5. check_geometry

```python
def check_geometry(self):
       for point, in self.do('initial/check_geometry'):
		print("problem with geometry at:", point)
       if not list(self.do('initial/check_geometry')):
       		print("No geometry problems")
```

*check_geometry* lists source-destinations in the network without coresponding network terminators, meaning they are not specified in *network_geometry* table either as start or end points. *check_geometry* uses *check_geometry.sql* SQL script where tables *sd_geometry* and *network_geometry* are joined and filtered leaving data on source-destination points without corrsponding start and end values in the *network_geometry* table.

```sql
SELECT
  sd_geometry.point
FROM
  sd_geometry LEFT OUTER JOIN
  network_geometry ON network_geometry.start=sd_geometry.point
WHERE
  network_geometry.start IS NULL
INTERSECT
SELECT
  sd_geometry.point
FROM
  sd_geometry LEFT OUTER JOIN
  network_geometry ON network_geometry.end=sd_geometry.point
WHERE
  network_geometry.end IS NULL
```
### 6. fix_geometry

```python
def fix_geometry(self,range):
        self.do('initial/fix_geometry',{'range':range})
        self.point_from_network_sd()
        self.check_geometry()
```

*fix_geometry* binds points into groups of points each with a representative point. *fix_geometry* operates *fix_geometry.sql* SQL script which creates *cooridinated_point* and *point_group* tables and temporary *point_groupper* table using *point*, *network_geometry* and *sd_geometry* tables. 

while *coordinated_point* and *point_groupper* tables serve as helper constructions, main focus is on *point_group* table which contains data on point representative of each point. *point_groupper* selects pairs of points from *coordinated_point* table and itself, selects which of these points are representatives of other points and writes results in the *point_group* table.

```sql
WITH RECURSIVE
  point_groupper(point_ref,point,x,y) AS (
  SELECT
    point,point,x,y
  FROM
    coordinated_point
  UNION
  SELECT
    pf1.point_ref,pf2.point,pf2.x,pf2.y
  FROM
    point_groupper as pf1,
    coordinated_point as pf2
  WHERE
   pf1.point != pf2.point AND
   pf1.point_ref < pf2.point AND
   abs(pf1.x - pf2.x) < :range AND
   abs(pf1.y - pf2.y) < :range
   )
INSERT INTO point_group (point_representative,point)
SELECT
  min(point_ref),point
FROM
  point_groupper
GROUP BY
  point;
```

*sd_geometry*, *network_geometry* and *network_properties* tables are updated with data from *point_group* table. 

