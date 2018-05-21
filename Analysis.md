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

```python
	self.transaction("analysis/update_sources",new_sources_value)
```
