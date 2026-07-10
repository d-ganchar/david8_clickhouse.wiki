### WITH expression

```python
from david8.expressions import col as c
from david8.expressions import interval
from david8.expressions import val as v
from david8.functions import sub
from david8.predicates import between, eq_c

from david8_clickhouse.functions import to_date

(
    qb
    .with_expr(
        v('2026-06-01 15:23:00').as_('ts_upper_bound'),
        to_date('ts_upper_bound').as_('event_date'),
        sub('ts_upper_bound', interval().hour(1)).as_('ts_lower_bound'),
    )
    .select('*')
    .from_table('hits')
    .where(
        eq_c('EventDate', 'event_date'),
        between('EventTime', c('ts_lower_bound'), c('ts_upper_bound'))
    )
).get_sql()
# WITH '2026-06-01 15:23:00' AS ts_upper_bound,
#      toDate(ts_upper_bound) AS event_date,
#     (ts_upper_bound - INTERVAL 1 HOUR) AS ts_lower_bound
#   SELECT * FROM hits
#    WHERE EventDate = event_date AND
#  EventTime BETWEEN ts_lower_bound AND ts_upper_bound

```

### ARRAY JOIN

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
```

### LEFT ARRAY JOIN

```python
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

### FINAL

```python
qb.select('name').from_table('events', final=True)  # SELECT name FROM events FINAL
```

### SAMPLE

```python
qb.select('*').from_table('visits').sample(10000000) # SELECT * FROM visits SAMPLE 10000000
qb.select('*').from_table('visits').sample(0.1, 0.5) # SELECT * FROM visits SAMPLE 0.1 OFFSET 0.5
```

### LIMIT BY

```python
qb.select('*').from_table('tbl').limit_by()
# SELECT * FROM tbl LIMIT BY ALL

qb.select('*').from_table('tbl').limit_by('col1', limit=10, offset=50).limit(100)
# SELECT * FROM tbl LIMIT 10, 50 BY col1 LIMIT 100
```

### Functions

:bulb: See available [functions](https://github.com/d-ganchar/david8_clickhouse/blob/main/david8_clickhouse/functions.py). Tests and use cases:  [test_functions](https://github.com/d-ganchar/david8_clickhouse/blob/main/tests/test_functions.py), [test_table_functions.py](https://github.com/d-ganchar/david8_clickhouse/blob/main/tests/test_table_functions.py)

example:

```python
from david8.expressions import interval
from david8.expressions import val as v
from david8.functions import now_, sub
from david8.predicates import eq
from david8.predicates import eq_c

from david8_clickhouse import get_qb
from david8_clickhouse.cast_types import string, uint8
from david8_clickhouse.functions import iceberg_s3, postgresql, prometheus_query_range, redis_
from david8_clickhouse.functions import multi_if, dict_get, yyyymmdd_to_date, parse_datetime_best_effort
from david8_clickhouse.functions_table import s3, url_
from david8_clickhouse.input_output_formats import CSV

qb = get_qb()
(
    qb
    .select(
        multi_if(
            (eq('status', 'unknown'), 'new_status'),
            (eq('status', 'old_status'), v('legacy')),
            else_='status',
        ).as_('fixed_status'),
        dict_get('dicts.currencies', 'full_name', 'currency_char').as_('currency'),
        yyyymmdd_to_date(20260101).as_('date'),
        parse_datetime_best_effort(v('2026-01-01')).as_('date')
    )
).get_sql()
# SELECT multiIf(status = %(p1)s, new_status, status = %(p2)s, 'legacy', status) AS fixed_status,
#        dictGet('dicts.currencies', 'full_name', currency_char) AS currency,
#        YYYYMMDDToDate(20260101) AS date,
#        parseDateTimeBestEffort('2026-01-01') AS date
# {'p1': 'unknown', 'p2': 'old_status'}

qb.select('*').from_expr(
    url_(
        'http://data/path/date=*/country=*/code=*/*.parquet',
        CSV,
        [
            ('name', string),
            ('price', uint8),
        ],
        {
            'Accept': 'text/csv; charset=utf-8',
            'Accept-Language': 'en-US,en;',
        }
    )
).get_sql()
# SELECT * FROM url(
#  'http://data/path/date=*/country=*/code=*/*.parquet',
#  'CSV',
#  'name String, price UInt8',
#  headers=('Accept'='text/csv; charset=utf-8', 'Accept-Language'='en-US,en;'
#  ))

(
    qb
    .insert()
    .into_table_fn(url_('http://data/path/date=*/country=*/code=*/*.parquet'))
    .from_select(qb.select('*').from_table('t'))
).get_sql()
# INSERT INTO FUNCTION url('http://data/path/date=*/country=*/code=*/*.parquet') SELECT * FROM t

qb.select('*').from_expr(s3(
    'https://public-datasets.com/test.csv',
    'creds',
    data_format=CSV,
    structure=[
        ('name', string),
        ('price', uint8),
    ],
    compression_method='gzip',
)).get_sql()
# SELECT * FROM s3(
#      creds,
#      url='https://public-datasets.com/test.csv',
#      format='CSV',
#      structure='name String, price UInt8',
#      compression_method='gzip'
# )

qb.select('*').from_expr(iceberg_s3(creds='creds', compression_method='gzip', filename='test_table')).get_sql()
# SELECT * FROM icebergS3(creds, filename='test_table', compression_method='gzip')

(
    qb
    .select('*')
    .from_expr(postgresql(
        creds='mypg',
        table=qb.select('*').from_table('tbl1').where(eq_c('col1', 'col2')))
    )
).get_sql()
# SELECT * FROM postgresql(mypg, table=(SELECT * FROM tbl1 WHERE col1 = col2))

(
    qb.insert().into_table_fn(redis_(
        'redis1:6379',
        'metrics',
        [
            ('name', string),
            ('value', uint8),
        ],
    ))
    .from_select(qb.select('name', 'value').from_table('t'))
).get_sql()
# INSERT INTO FUNCTION redis('redis1:6379', 'metrics', 'name String, value UInt8') SELECT name, value FROM t

(
    qb
    .select('*')
    .from_expr(prometheus_query_range(
        'table',
        'rate(http_requests{job="prometheus"}[10m])[1h:10m]',
        sub(now_(), interval().minute(10)),
        now_(),
        interval().minute(1),
        'db'
    ))
).get_sql()
# SELECT * FROM prometheusQueryRange(
# 'db',
# 'table',
# 'rate(http_requests{job="prometheus"}[10m])[1h:10m]',
# (now() - INTERVAL 10 MINUTE),
# now(),
# INTERVAL 1 MINUTE)
```
