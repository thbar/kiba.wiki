Kiba Pro `SQLBulkInsert` destination tightly integrates with the [Sequel](https://github.com/jeremyevans/sequel) rubygem in order to provide an efficient & flexible way to insert large batches of row.

Since Kiba Pro v1.1, you can also achieve batch upsert on Postgres (via `INSERT ON CONFLICT`) - see notes below for more information.

__Currently tested against__: PostgreSQL 9.5-11, MySQL 5.5-8, Ruby 2.2-2.6.

__Important note__: all the rows must be `Hash` instances with exactly the same keys. An error will be raised otherwise.

## Typical use

```ruby
require 'kiba-pro/destinations/sql_bulk_insert'

destination Kiba::Pro::Destinations::SQLBulkInsert,
  # NOTE: a live Sequel connection can also be passed here instead
  database: ENV.fetch('DATABASE_URL'),
  table: :products,
  buffer_size: 20_000
```

You can tweak the buffer size - make sure to benchmark your setup before doing so!

### row_pre_processor option

You can massage the row before its insertion using the `row_pre_processor` callback.

```ruby
destination Kiba::Pro::Destinations::SQLBulkInsert,
  row_pre_processor: -> (row) { xxx }
```

Where `xxx` can be:
- some recomputation of the row (e.g.:  `row.except(:created_at)`)
- `nil` to indicate that the row should not be inserted
- an `Array` of rows (e.g.: `[row.fetch(:first_sub_row), row.fetch(:second_sub_row)]`

### before_flush and after_initialize options

These callbacks are mostly useful when you write to 2 destinations at once, with foreign key constraints requiring that the first destination is always flushed before the second:

```ruby
first_destination = nil

destination Kiba::Pro::Destinations::SQLBulkInsert,
  after_read: -> (d) { first_destination = d }

destination Kiba::Pro::Destinations::SQLBulkInsert,
  before_flush: -> { first_destination.flush }
```

## Postgres "INSERT ON CONFLICT" support

Kiba Pro v1.1 adds a `dataset` keyword parameter to let you dynamically adjust the target dataset:

```ruby
destination Kiba::Pro::Destinations::SQLBulkInsert,
  dataset: -> (dataset) {
    # manipulate the dataset here then return it, e.g.:
    dataset.insert_conflict(target: :id)
  }
```

See [Sequel postgres documentation](https://github.com/jeremyevans/sequel/blob/master/doc/postgresql.rdoc#insert-on-conflict-support) for full syntax.

To stop the insert if a row with the id already exists, use:

```ruby
dataset.insert_conflict(target: :id)
```

One can also work with a given constraint, instead of a target:

```ruby
dataset.insert_conflict(constraint: xyz)
```

To replace only a few columns with new values in case of update, you must explicitly refer to new values with `Sequel[:excluded]`:

```ruby
dataset.insert_conflict(
  target: :id,
  update: {
    price: Sequel[:excluded][:price],
    quantity: Sequel[:excluded][:quantity]
  }
)
```

To replace all columns except a few, here is a nice trick:

```ruby
update_clause = (db[:items].columns - [:id]).to_h { |c| [c, Sequel[:excluded][c] }

source Kiba::Pro::Destinations::SQLBulkInsert,
  # SNIP
  dataset: -> (dataset) {
    dataset.insert_conflict(
      target: :id,
      update: update_clause
    )
  }
```

One can also refer to both replaced and previous values, e.g.:

```ruby
dataset: -> (dataset) {
  dataset.insert_conflict(
    target: :id,
    update: {
      count: Sequel[:excluded][:count] + Sequel[:counters][:count]
    }
  )
}
```

Finally, one can conditionally decide to update using the `update_where` Sequel keyword:

```ruby
dataset: -> (dataset) {
  dataset.insert_conflict(
    target: :id,
    update: { ... },
    update_where: {Sequel[:excluded][:updated_at] >= Sequel[:items][:updated_at]}
```
