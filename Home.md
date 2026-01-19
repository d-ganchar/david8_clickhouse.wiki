To install:

```bash
$ pip install david8-clickhouse
```

To init ClickHouse query builder:

```python
from david8_clickhouse import get_qb

qb = get_qb()
```

**Implementations:**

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

print(query.get_sql())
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

print(query.get_sql())
# SELECT column, array_column, array_column2 FROM table_name LEFT ARRAY JOIN array_column AS alias1, array_column2 AS alias2
```

### [Create Table](https://clickhouse.com/docs/sql-reference/statements/create/table)

```python
query = (qb
    .create_table_as(
       qb.select('name', 'created_at').from_table('events'),
       'events_copy',
       'maintenance'
    )
    .order_by('created_at', 'name')
    .partition_by(to_date('created_at'), 'name')
    .on_cluster('{cluster}')
    .engine('MergeTree')
)

# CREATE TABLE maintenance.events_copy ON CLUSTER {cluster}
# ENGINE = MergeTree 
# PARTITION BY (toDate(created_at), name) 
# ORDER BY (created_at, name)
# AS SELECT name, created_at FROM events',
```

### [Dropping Partitions](https://clickhouse.com/docs/managing-data/drop_partition)

```python
qb.drop_partitions('events', ['2026-01-01', '2026-01-02'], 'raw', on_cluster='{cluster}')
# ALTER TABLE raw.events ON CLUSTER {cluster} DROP PARTITION '2026-01-01', DROP PARTITION '2026-01-02',
```

### String functions
[functions_str.py](https://github.com/d-ganchar/david8_clickhouse/blob/main/david8_clickhouse/functions_str.py) module implements functions for string manipulation (or string operations). [concatWithSeparator](https://clickhouse.com/docs/sql-reference/functions/string-functions#concatWithSeparator) example:

```python
from david8.expressions import val
from david8_clickhouse.functions_str import concat_with_separator

(
    qb
    .select(
        concat_with_separator(
            val('sep_'),
            'col1',
            1,
            'col2',
            0.5,
            val('static_value')
        ).as_('alias')
    )
    .from_table('table_name')
).get_sql()
# SELECT concatWithSeparator('sep_', col1, '1', col2, '0.5', 'static_value') AS alias FROM table_name
```

For other examples see [test_functions_str.py](https://github.com/d-ganchar/david8_clickhouse/blob/main/tests/test_functions_str.py)

### [FINAL Modifier](https://clickhouse.com/docs/sql-reference/statements/select/from#final-modifier)

```python
qb.select('name').from_table('events', final=True)  # SELECT name FROM events FINAL
```

### Conditional Functions

see [functions_conditional.py](https://github.com/d-ganchar/david8_clickhouse/blob/main/david8_clickhouse/functions_conditional.py) module and [test_functions_conditional.py](https://github.com/d-ganchar/david8_clickhouse/blob/main/tests/test_functions_conditional.py). `multiIf` example:

```python
qb.select(multi_if(
    (eq('status', 'unknown'), 'new_status'),
    (eq('status', 'old_status'), val('legacy')),
    else_='status',
))
# SELECT multiIf(status = %(p1)s, new_status, status = %(p2)s, 'legacy', status)
# {'p1': 'unknown', 'p2': 'old_status'}
```

### etc
- Dictionaries functions - [test_functions_dict](https://github.com/d-ganchar/david8_clickhouse/blob/main/tests/test_functions_dict.py)
- Dates and times functions - [test_functions_dates_times](https://github.com/d-ganchar/david8_clickhouse/blob/main/tests/test_functions_dates_times.py)
- [test_cast](https://github.com/d-ganchar/david8_clickhouse/blob/main/tests/test_cast.py)
- [Issues](https://github.com/d-ganchar/david8_clickhouse/issues) / [Milestones](https://github.com/d-ganchar/david8_clickhouse/milestones)