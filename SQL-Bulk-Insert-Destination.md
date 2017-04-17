Kiba Pro `SQLBulkInsert` destination provides an efficient & flexible way to insert large batches of row.

__Currently tested against__: PostgreSQL 9.2-9.6. Should work with MySQL (official support coming soon).

__Important note__: all the rows must be `Hash` instances with exactly the same keys. An error will be raised otherwise.

## Typical use

```ruby
require 'kiba-pro/destinations/sql_bulk_insert`

destination Kiba::Pro::Destinations::SQLBulkInsert,
  # NOTE: a live Sequel connection can also be passed here instead
  database: ENV.fetch('DATABASE_URL'),
  table: :products,
  buffer_size: 20_000
```

You can tweak the buffer size - make sure to benchmark your setup before doing so!

## Advanced options

### row_pre_processor

You can massage the row before its insertion using the `row_pre_processor` callback.

```ruby
destination Kiba::Pro::Destinations::SQLBulkInsert,
  row_pre_processor: -> (row) { xxx }
```

Where `xxx` can be:
- some recomputation of the row (e.g.:  `row.except(:created_at)`)
- `nil` to indicate that the row should not be inserted
- an `Array` of rows (e.g.: `[row.fetch(:first_sub_row), row.fetch(:second_sub_row)]`

### before_flush and after_initialize

These callbacks are mostly useful when you write to 2 destinations at once, with a foreign key constraints requiring that the first destination is always flushed before the second:

```ruby
first_destination = nil

destination Kiba::Pro::Destinations::SQLBulkInsert,
  after_read: -> (d) { first_destination = d }

destination Kiba::Pro::Destinations::SQLBulkInsert,
  before_flush: -> { first_destination.flush }
```
