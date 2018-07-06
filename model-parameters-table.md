[[Back|Tables overview]]

*model_parameters* table contains data on model parameters: od id of a point, number of origins, number of destinations, selectivity and convolution.

*model_parameters* table is written by the *insert_model_parameters.sql*' and *update_od_selectivity.sql* scripts. *insert_model_parameters.sql* script uses *od_properties* and *od_geometry* tables.

| od_id | origins | destinations | selectivity | convolution_start | convolution_size | convolution_intensity |
|-------|---------|--------------|-------------|-------------------|------------------|-----------------------|
|       |         |              |             |                   |                  |                       |

