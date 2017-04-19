Kiba Pro `SQLUpsert` destination provides a way to easily "insert or update" rows (one by one).

__Currently tested against__:  PostgreSQL 9.5-9.6 (using `ON CONFLICT UPDATE`). MySQL support coming soon.

## Typical use

Here we will insert products if their SKU isn't present yet and will update them otherwise:

```ruby
require 'kiba-pro/destinations/sql_upsert'

destination Kiba::Pro::Destination::SQLUpsert,
  # NOTE: you can also pass a live Sequel connection instead of the database url
  database: ENV.fetch('DATABASE_URL'),
  table: :products,
  unique_key: :sku
```

## Update data vs Insert data

To provide different data in the case the record is updated (vs inserted), use the `update_row_pre_processor` parameter:

```ruby
require 'active_support/core_ext/hash/except'

destination Kiba::Pro::Destination::SQLUpsert,
  update_row_pre_processor: -> (row) { row.except(:created_at) }
```