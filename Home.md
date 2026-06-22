### Install

```bash
$ pip install david8-clickhouse
```

:bulb: [See](https://github.com/d-ganchar/david8/wiki/Quick-Start) how to enable logging and format SQL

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

See:
- [DQL](https://github.com/d-ganchar/david8_clickhouse/wiki/DQL)

### Links
- [test_cast](https://github.com/d-ganchar/david8_clickhouse/blob/main/tests/test_cast.py) and [tests](https://github.com/d-ganchar/david8_clickhouse/tree/main/tests)
- [Issues](https://github.com/d-ganchar/david8_clickhouse/issues) / [Milestones](https://github.com/d-ganchar/david8_clickhouse/milestones) / [Releases](https://github.com/d-ganchar/david8_clickhouse/releases)
- [david8](https://github.com/d-ganchar/david8/wiki) Wiki