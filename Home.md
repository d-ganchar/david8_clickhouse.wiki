### Install

```bash
$ pip install david8-clickhouse
```

### Query example

```python
from david8.predicates import ne, ne_c
from david8.expressions import col
from david8.joins import left
from david8.functions import count
from david8_clickhouse import get_qb
from david8_clickhouse.functions_dict import dict_get

qb = get_qb()
query = (
    qb.with_(
        (
            'events',
            qb.select(
                'system_name',
                dict_get('providers', 'name', 'provider_id').as_('provider_name'),
                'day'
            )
            .from_table('legacy_events')
            .where(ne('version', 'v1'))
            .union(
                qb
                .select('name', 'provider', 'day')
                .from_table('events_v2')
                .where(ne_c('name', 'full_name'))
            )
        )
    )
    .select(
        col('n.real_name').as_('name'),
        col('e.provider_name').as_('provider_name'),
        col('e.day').as_('day'),
        count('*').as_('events_count')
    )
    .from_table('events', 'e')
    .join(left().table('event_names').as_('n').using('system_name'))
    .group_by('n.real_name', 'e.day', 'e.provider_name')
    .order_by_desc('e.day')
)

print(query.get_sql())
# WITH events AS (
#    SELECT system_name,
#           dictGet('providers', 'name', provider_id) AS provider_name,
#           day
#      FROM legacy_events
#     WHERE version != %(p1)s
#     UNION ALL
#    SELECT name,
#           provider,
#           day
#      FROM events_v2
#     WHERE name != full_name
# )
# SELECT n.real_name AS name,
#        e.provider_name AS provider_name,
#        e.day AS day,
#        count(*) AS events_count
#   FROM events AS e
#   LEFT JOIN event_names AS n USING (system_name)
#  GROUP BY n.real_name, e.day, e.provider_name
#  ORDER BY e.day DESC

print(query.get_parameters())  # {'p1': 'v1'}
```

**Implementations**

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
# AS SELECT name, created_at FROM events
```

### [Dropping Partitions](https://clickhouse.com/docs/managing-data/drop_partition)

```python
qb.drop_partitions('events', ['2026-01-01', '2026-01-02'], 'raw', on_cluster='{cluster}')
# ALTER TABLE raw.events ON CLUSTER {cluster} DROP PARTITION '2026-01-01', DROP PARTITION '2026-01-02'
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

### etc
- [test_cast](https://github.com/d-ganchar/david8_clickhouse/blob/main/tests/test_cast.py) and [tests](https://github.com/d-ganchar/david8_clickhouse/tree/main/tests)
- [Issues](https://github.com/d-ganchar/david8_clickhouse/issues) / [Milestones](https://github.com/d-ganchar/david8_clickhouse/milestones) / [Releases](https://github.com/d-ganchar/david8_clickhouse/releases)
- [david8](https://github.com/d-ganchar/david8/wiki) Wiki