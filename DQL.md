### [ARRAY JOIN](https://clickhouse.com/docs/sql-reference/statements/select/array-join)

```python
from david8.expressions import col, val
from david8_clickhouse import get_qb
from david8_clickhouse.joins import array_join, left_array_join

query = (
    qb
    .select('column', 'array_column')
    .from_table('table_name')
    .join(array_join('array_column'))
)
# SELECT column, array_column FROM table_name ARRAY JOIN array_column

query = (
    qb
    .select('column', 'array_column', 'array_column2')
    .from_table('table_name')
    .join(left_array_join(
        col('array_column').as_('alias1'),
        col('array_column2').as_('alias2'))
    )
)
# SELECT column, array_column, array_column2 FROM table_name
# LEFT ARRAY JOIN array_column AS alias1, array_column2 AS alias2
```

### [FINAL Modifier](https://clickhouse.com/docs/sql-reference/statements/select/from#final-modifier)

```python
qb.select('name').from_table('events', final=True)  # SELECT name FROM events FINAL
```

### Functions

| Description   |      Examples / Tests      |  module |
|----------|:-------------:|------:|
| [conditional](https://clickhouse.com/docs/sql-reference/functions/conditional-functions) |  [test_functions_conditional.py](https://github.com/d-ganchar/david8_clickhouse/blob/main/tests/test_functions_conditional.py) | [functions_conditional.py](https://github.com/d-ganchar/david8_clickhouse/blob/main/david8_clickhouse/functions_conditional.py) |
| [string](https://clickhouse.com/docs/sql-reference/functions/string-functions) |  [test_functions_str.py](https://github.com/d-ganchar/david8_clickhouse/blob/main/tests/test_functions_str.py) | [functions_str.py](https://github.com/d-ganchar/david8_clickhouse/blob/main/david8_clickhouse/functions_str.py) |
| [dictionaries](https://clickhouse.com/docs/sql-reference/functions/ext-dict-functions) |  [test_functions_dict.py](https://github.com/d-ganchar/david8_clickhouse/blob/main/tests/test_functions_dict.py) | [functions_dict.py](https://github.com/d-ganchar/david8_clickhouse/blob/main/david8_clickhouse/functions_dict.py) |
| [dates and times](https://clickhouse.com/docs/sql-reference/functions/date-time-functions) |  [test_functions_dates_times.py](https://github.com/d-ganchar/david8_clickhouse/blob/main/tests/test_functions_dates_times.py) | [functions_dates_times.py](https://github.com/d-ganchar/david8_clickhouse/blob/main/david8_clickhouse/functions_dates_times.py) |
| [table functions](https://clickhouse.com/docs/sql-reference/table-functions) | [test_table_functions.py](https://github.com/d-ganchar/david8_clickhouse/blob/main/tests/test_table_functions.py) | [functions_table.py](https://github.com/d-ganchar/david8_clickhouse/blob/main/david8_clickhouse/functions_table.py) |