[[Back|Tables overview]]

*ring_total* table contains data on id of origin-destination point, ring placement of this point, numbers of destinations in this ring and sum of destinations from all of the prior rings

*ring_total* table is created by *create_ring_total.sql* script and written by the *insert_ring_total.sql* script. Both scripts are used by the *ring_total* function from the *intervening_opportunity* python script.

Table *ring_total* is filled using tables *ring* and *model_parameters* id of a origin-destination point, number of ring which the point is placed in, number of destinations in this ring and sum of destination from prior rings are selected and written in the corresponding columns.

| od_start_id | ring | destinations_in | destinations_prior |
|-------------|------|-----------------|--------------------|
|             |      |                 |                    |
