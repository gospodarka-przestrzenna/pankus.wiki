[[Back|Code]]

# InterveningOpportunity

## Parameters:

* `origins name` - default *'origins'*
* `destinations name` - default *'destinations'*
* `selectivity name` - default *'selectivity'*
* `convolution start name` - default *'conv_a'*
* `convolution size name` - default *'conv_b'*
* `convolution intensity name` - default *'conv_alpha'* 

## Functions:

### 1. __init__

```python
def __init__(self,**kwargs)
```

*__init__* uploads keyword arguments. If a value is missing *value* field is filled with default value.

### 2. import_model_parameters

*import_model_parameters* imports model parameters. If the values are not given default values from function init are used.

### 3. create_escape_fraction_selectivity

```python
create_escape_fraction_selectivity(efs)
```

use case:
```python
create_escape_fraction_selectivity(15)
```
results in creating selectivity parameter expressed as  natural logarithm of 15 divided by total number of destinations

creating selectivity, a parameter describing probability of object choosing a point as a destination,
taking into consideration other point placed between the object and considered point.
Sum of all destinations from table *model_parameters* is selected, then used to calculate selectivity value which is later updated in the *model_parameters* table.

Before being written in the table value of selectivity is multiplied by 1 000 000 to include its fractional part with high accuracy.When selectivity value is used in calculations it is divided by the same number.

*create_escape_fraction_selectivity* returns the value of selectivity

```python
self.do('intopp/update_od_selectivity',{'selectivity':selectivity*1000000})
```

### 4. build_uniform_rings

```python
build_uniform_rings(no_of_rings)
```

use case:
```python
build_uniform_rings(15)
```
results in creating 15 rings placed in equal distances from each other

*build_uniform_rings* builds specified in the *no_of_rings* parameter number of rings which are written in the table *ring* describing ring placement of a origin-destination point in the correlation to the second origin-destination point.
Function selects maximum value of distance from table distance then uses it to calculate a factor essential in rings creation.
During calculations maximum distance is multiplied by 1.0001 in order to move slightly the border of last ring so the furthest point in the network is included.
Table *ring* is filled using SQL script *insert_ring_uniform*
*insert_ring_uniform.sql* writes *ring* table using *point* and *distance* tables. *insert_ring_uniform.sql* script selects pairs of origin-destinations points from *point* table and matches them with corresponding ring, expressed as value of weight of distance between points multiplied by a factor calculated in the *buid_uniform_rings* fuction

```sql
INSERT INTO ring
SELECT DISTINCT
    p1.od_id,
    p2.od_id,
    (SELECT
        cast(weight*(:factor) as int)
    FROM
        distance as d
    WHERE
        d.start_id=p1.id AND
        d.end_id=p2.id
    LIMIT 1)
FROM
    point as p1,
    point as p2
WHERE
    p1.od_id NOT NULL AND
    p2.od_id NOT NULL;
```

### 5. build_weighted_rings

```python
build_weighted_rings(weight)
```

use case:
```python
build_weighted_rings(15)
```
results in placing origin-destination points in corresponding rings placed in equal distances from each other, expressed as the weight divided by given factor.

*build_weighted_rings* builds rings based on specified weight which are written in the table *ring* describing ring placement of a origin-destination point in the correlation to the second origin-destination point.
Function selects given weight as a factor essential in rings creation.
Table *ring* is filled using SQL script *insert_ring_uniform*
*insert_ring_weighted.sql* writes *ring* table using *point* and *distance* tables. *insert_ring_weighted.sql* script selects pairs of origin-destinations points from *point* table and matches them with corresponding ring, expressed as the value of weight of distance between points divided by a factor calculated in the *build_weighted_rings* fuction

```sql
INSERT INTO ring
SELECT DISTINCT
    p1.od_id,
    p2.od_id,
    (SELECT
        cast(weight/(:factor) as int)
    FROM
        distance as d
    WHERE
        d.start_id=p1.id AND
        d.end_id=p2.id
    LIMIT 1)
FROM
    point as p1,
    point as p2
WHERE
    p1.od_id NOT NULL AND
    p2.od_id NOT NULL;
```

### 6. get_max_distance

*get_max_distance* finds maximum distance in all distances and returns it using sql script *distance_maximum*:

```sql
SELECT
    max(weight)
FROM
    distance
```
### 6. ring_total

*ring_total* creates table *ring_total* containing data on number of destinations located in specified ring and sum of all the destinations from rings prior to the described ring.
Table is filled by SQL script *insert_ring_total.sql*.
*insert_ring_total.sql* writes *ring_total* table using *ring* and *model_parameters* tables, selecting from them id of a origin-destination point, number of ring which the point is placed in, number of destinations in this ring and sum of destination from prior rings

```sql
INSERT INTO ring_total
SELECT
    r.od_start_id,
    r.ring,
    sum(destinations),
    (SELECT
        CASE WHEN sum(destinations)
        IS NULL THEN 0
        ELSE sum(destinations)
        END
    FROM
        ring,
        model_parameters as odq
    WHERE
        od_start_id=r.od_start_id AND
        od_end_id=odq.od_id AND
        ring < r.ring)

FROM
    ring as r,
    model_parameters
WHERE
    od_end_id=od_id
GROUP BY
    r.od_start_id,
    r.ring;
```

### 7. normalize_motion_exchange

normalization of motion exchange. All the "objects" left in te network are set to be the new 100% of network population ("objects" that left the network in search for destinatons aren't included).
*normaliztion.sql* creates *temp_motion_exchange_fraction* table which contains sum of motion exchange fractions from *motion_exchange_fraction* table. Then results of motion exchange from *motion_exchange* and *motion_exchange_fraction* are divided by that sum and the respective tables are updated replacing their previous contents with normalized data.


```sql
DROP TABLE IF EXISTS temp_motion_exchange_fraction_total;
CREATE TABLE temp_motion_exchange_fraction_total (
    od_start_id INTEGER,
    total FLOAT
);

INSERT INTO  temp_motion_exchange_fraction_total
SELECT
    od_start_id,
    sum(fraction)
FROM
    motion_exchange_fraction
GROUP BY
    od_start_id;


UPDATE motion_exchange_fraction
SET fraction=(
    SELECT
        motion_exchange_fraction.fraction/tmeft.total
    FROM
        temp_motion_exchange_fraction_total as tmeft
    WHERE
        tmeft.od_start_id=motion_exchange_fraction.od_start_id
    LIMIT 1
    );

UPDATE motion_exchange
SET motion_exchange=(
    SELECT
        motion_exchange.motion_exchange/tmeft.total
    FROM
        temp_motion_exchange_fraction_total as tmeft
    WHERE
        tmeft.od_start_id=motion_exchange.od_start_id
    LIMIT 1
    );
```

### 8. destination_shift

*destiations_shift* function updates values of *destinations* parameter in the *model_parameters* table according to motion exchange results. *destination_shift* operates *destination_shift.sql* SQL script

```sql
UPDATE model_parameters
SET
    destinations=(
        (SELECT sum(motion_exchange) FROM motion_exchange WHERE od_end_id=model_parameters.od_id)*
        (SELECT sum(destinations) FROM model_parameters)/(SELECT sum(origins) FROM model_parameters)
    )
```

### 9. general_shift

*general_shift* function updates values of *destinations* and *origins* parameters in the *model_parameters* table according to motion exchange results. *general_shift* operates *general_shift.sql* SQL script.

```sql
UPDATE model_parameters
SET
    destinations=(
        (SELECT sum(motion_exchange) FROM motion_exchange WHERE od_end_id=model_parameters.od_id)*
        (SELECT sum(destinations) FROM model_parameters)/(SELECT sum(origins) FROM model_parameters)
    ),
    origins=(SELECT sum(motion_exchange) FROM motion_exchange WHERE od_end_id=model_parameters.od_id)
``

### 10. origins_shift

*origins_shift* function updates values of *origins* parameter in the *model_parameters* table according to motion exchange results. *origins_shift* operates *origins_shift.sql* SQL script.

```sql
UPDATE model_parameters
SET
    origins=(
    SELECT
        sum(motion_exchange)
    FROM
        motion_exchange
    WHERE
        od_end_id=model_parameters.od_id)
```

### 11. save_intopp_parameters

*save_model_parameters* inserts new parameters into *od_properties* table using *save_parameters.sql* SQL script. *save_parameters.sql* writes *od_properties* table with data from *model_parameters* table.

```sql
INSERT INTO od_properties
    SELECT
        od_id,
        :origins_new_name,
        origins
    FROM
        model_parameters;

INSERT INTO od_properties
    SELECT
        od_id,
        :destinations_new_name,
        destinations
    FROM
        model_parameters;

INSERT INTO od_properties
    SELECT
        od_id,
        :selectivity_new_name,
        selectivity
    FROM
        model_parameters;
```

### 12. motion_exchange

*motion_excahnge* function calculates numbers of transported "objects". Results are written in the *motion_exchange* table, describing accurate quantity of transported "objects" and *motion_exchange_fraction* table, describing the same amounts in a form of fractions, using SQL scripts: *create_motion_exchange.sql*, *insert_motion_exchange* and *insert_motion_exchange_fracton.sql*. Due to the model nature especially importatnt are fraction of "objects" which found destination in a chosen ring and fraction of "objects" which found destinations in the previous rings. *motion_exchange* function uses data stored in tables *ring*, *ring_total* and *model_parameters*.

```python
self.do('intopp/create_motion_exchange')
```

```python
self.transaction('intopp/insert_motion_exchange',motion_exchange)
self.transaction('intopp/insert_motion_exchange_fraction',motion_exchange)
```

### 13. convolution_cdf 

### 14. convolution_mix

### 15. save_model_parameters

