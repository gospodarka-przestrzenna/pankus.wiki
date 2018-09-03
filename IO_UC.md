[[Back|Code]]

# InterveningOpportunity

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
create_escape_fraction_selectivity(15)
```
results in creating selectivity parameter expressed as  natural logarithm of 15 divided by total number of destinations

### 4. build_uniform_rings

use case:
```python
build_uniform_rings(15)
```
results in creating 15 rings placed in equal distances from each other

### 5. build_weighted_rings

use case:
```python
build_weighted_rings(15)
```
results in placing origin-destination points in corresponding rings placed in equal distances from each other, expressed as the weight divided by given factor.

### 6. get_max_distance

*get_max_distance* finds maximum distance in all distances and returns it using sql script *distance_maximum*:

### 6. ring_total

*ring_total* creates table *ring_total* containing data on number of destinations located in specified ring and sum of all the destinations from rings prior to the described ring.
Table is filled by SQL script *insert_ring_total.sql*.

### 7. normalize_motion_exchange

normalization of motion exchange. All the "objects" left in te network are set to be the new 100% of network population ("objects" that left the network in search for destinatons aren't included).
*normaliztion.sql* creates *temp_motion_exchange_fraction* table which contains sum of motion exchange fractions from *motion_exchange_fraction* table. Then results of motion exchange from *motion_exchange* and *motion_exchange_fraction* are divided by that sum and the respective tables are updated replacing their previous contents with normalized data.

### 8. destination_shift

*destiations_shift* function updates values of *destinations* parameter in the *model_parameters* table according to motion exchange results. *destination_shift* operates *destination_shift.sql* SQL script

### 9. general_shift

*general_shift* function updates values of *destinations* and *origins* parameters in the *model_parameters* table according to motion exchange results. *general_shift* operates *general_shift.sql* SQL script.

### 10. origins_shift

*origins_shift* function updates values of *origins* parameter in the *model_parameters* table according to motion exchange results. *origins_shift* operates *origins_shift.sql* SQL script.

### 11. save_intopp_parameters

*save_model_parameters* inserts new parameters into *od_properties* table using *save_parameters.sql* SQL script. *save_parameters.sql* writes *od_properties* table with data from *model_parameters* table.

### 12. motion_exchange

*motion_excahnge* function calculates numbers of transported "objects". Results are written in the *motion_exchange* table, describing accurate quantity of transported "objects" and *motion_exchange_fraction* table, describing the same amounts in a form of fractions, using SQL scripts: *create_motion_exchange.sql*, *insert_motion_exchange* and *insert_motion_exchange_fracton.sql*. Due to the model nature especially importatnt are fraction of "objects" which found destination in a chosen ring and fraction of "objects" which found destinations in the previous rings. *motion_exchange* function uses data stored in tables *ring*, *ring_total* and *model_parameters*.

### 13. convolution_cdf 

### 14. convolution_mix

### 15. save_model_parameters

