Kiba Pro `SQLBulkInsert` destination provides an efficient & flexible way to insert large batches of row.

__Currently tested against__: PostgreSQL 9.2-9.6. Should work with MySQL (official support coming soon).

## Typical use

```
require 'kiba-pro/destinations/sql_bulk_insert`

destination Kiba::Pro::Destinations::SQLBulkInsert,
  # NOTE: a live Sequel connection can also be passed here instead
  database: ENV.fetch('DATABASE_URL'),
  table: :products,
  buffer_size: 20_000
```

## Advanced options

### row_pre_processor

You can massage the row before its insertion using the `row_pre_processor` callback.

```
destination Kiba::Pro::Destinations::SQLBulkInsert,
  row_pre_processor: -> (row) { xxx }
```

Where `xxx` can be:
- some recomputation of the row (e.g.:  `row.except(:created_at)`)
- `nil` to indicate that the row should not be inserted
- an `Array` of rows (e.g.: `[row.fetch(:first_sub_row), row.fetch(:second_sub_row)]`