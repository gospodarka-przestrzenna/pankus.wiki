[[Back|Home]]

# Analysis Class

## Functions:

### 1. solve_for_sources

```python
	def solve_for_sources(self):
```

Let A*S=D where:

D - destination satisfied vector 

A - motion exchange matrix 

and S - sources vector.

This function solves S=A\D. Output - new sources parameters - is stored in the *parameters* table.

*update_sources* SQL script is used to save the results as new sources.

```python
	self.transaction("analysis/update_sources",new_sources_value)
```

*update_sources.sql* updates *model_parameters* table with data exported from python script

```sql
UPDATE model_parameters
SET sources=:sources
WHERE sd_id=:sd_id
```
