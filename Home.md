### Install and Initialization

```bash
$ pip install david8-clickhouse
```

```python
from david8_clickhouse import get_qb

qb = get_qb()
```

:bulb: [See](https://github.com/d-ganchar/david8/wiki/Quick-Start) **core API** and how to enable logging and format SQL

:bulb: Use the [breaking change](https://github.com/d-ganchar/david8_clickhouse/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22breaking%20change%22) label to track backward-incompatible changes across future [releases](https://github.com/d-ganchar/david8_clickhouse/releases)

### Query example

```python
from david8.predicates import ne, ne_c
from david8.expressions import col, desc as d
from david8.joins import left
from david8.functions import count
from david8_clickhouse import get_qb
from david8_clickhouse.functions import dict_get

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
    .order_by(d('e.day'))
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

See:
- [DQL](https://github.com/d-ganchar/david8_clickhouse/wiki/DQL)
- [DDL](https://github.com/d-ganchar/david8_clickhouse/wiki/DDL)
- [Manipulating Partitions](https://github.com/d-ganchar/david8_clickhouse/wiki/Manipulating-Partitions)

### Links
- [test_cast](https://github.com/d-ganchar/david8_clickhouse/blob/main/tests/test_cast.py) and [tests](https://github.com/d-ganchar/david8_clickhouse/tree/main/tests)
- [Issues](https://github.com/d-ganchar/david8_clickhouse/issues) / [Milestones](https://github.com/d-ganchar/david8_clickhouse/milestones)
- [david8](https://github.com/d-ganchar/david8/wiki) Wiki

### Package Structure
```bash
├── core                     # core extension
├── functions_conditional.py # Deprecated since 0.7.0b1, will be removed in 0.1.0. Use functions.py
├── functions_dates_times.py # Deprecated since 0.7.0b1, will be removed in 0.1.0. Use functions.py
├── functions_dict.py        # Deprecated since 0.7.0b1, will be removed in 0.1.0. Use functions.py
├── functions_str.py         # Deprecated since 0.7.0b1, will be removed in 0.1.0. Use functions.py
├── functions_table.py       # Deprecated since 0.7.0b1, will be removed in 0.1.0. Use functions.py
# public API
├── cast_types.py            # clickhouse types: UInt64, float64...
├── functions.py             # clickhouse functions: s3(), parse_datetime_best_effort()...
├── joins.py                 # clickhouse joins: array_join(), left_array_join()...
├── input_output_formats.py  # clickhouse formats: TAB_SEPARATED, JSON_EACH_ROW...
└── protocols
```