[[Back|Code]]

# Analysis Class

## Functions:

### 1. solve_for_origins

```python
	def solve_for_origins(self):
```

Let A*O=D where:

D - destination satisfied vector 

A - motion exchange matrix 

and O - origins vector.

This function solves O=A\D. Output - new origins parameters - is stored in the *parameters* table.

*update_origins* SQL script is used to save the results as new origins.

```python
	self.transaction("analysis/update_origins",new_origins_value)
```

*update_origins.sql* updates *model_parameters* table with data exported from python script

```sql
UPDATE model_parameters
SET origins=:origins
WHERE od_id=:od_id
```
