## include directory

This directory contains reusable **Python functions and SQL queries** used by Airflow DAGs.

DAG files in the `dags/` directory should import logic from this folder instead of embedding complex logic directly in the DAG definition.

### Example

```python
from include.data_processing import transform_data
```


## plugins directory

This directory is used to extend or customize the Airflow user interface and functionality.

## tests directory

This directory contains tests for DAGs and related logic.

You can use PyTest to test tasks, utility functions, and workflow logic defined in the project.