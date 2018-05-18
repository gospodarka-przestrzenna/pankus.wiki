[[Back|Tables overview]]

*model_parameters* table contains data on model parameters: sd id of a point, number of sources, number of destinations, selectivity and convolution.

*model_parameters* table is written by the *insert_model_parameters.sql*' and *update_sd_selectivity.sql* scripts. *insert_model_parameters.sql* script uses *sd_properties* and *sd_geometry* tables.

| sd_id | sources | destinations | selectivity | convolution_start | convolution_size | convolution_intensity |
|-------|---------|--------------|-------------|-------------------|------------------|-----------------------|
|       |         |              |             |                   |                  |                       |

