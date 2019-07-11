Kiba Pro `SQL` source provides an efficient way to read large volumes of rows.

__Currently tested against__: PostgreSQL 9.3-9.6 (MySQL should work fine too), Ruby 2.2-2.5.

Here is a typical use (wrapping the Sequel connection in a block to ensure automatic close after processing):

```ruby
require 'kiba-pro/sources/sql'

Sequel.connect(connection_config) do |db|
  Kiba.run(Kiba.parse do
    source Kiba::Pro::Sources::SQL,
      database: db,
      query: "SELECT * FROM items"
    # SNIP
  end)
end
```

You can also specify the query using the [Sequel](http://sequel.jeremyevans.net/) DSL, for instance:

```ruby
source Kiba::Pro::Sources::SQL,
  database: db,
  query: -> (db) { db[:items].where('updated_at >= ?', last_updated_at).limit(1000) }
```

To read large amounts of data, it is recommended to either use a cursor (for Postgres) like this:

```ruby
query: -> (db) { db[:items].where(...).use_cursor }
```

or to use streaming support (officialized in Kiba Pro 1.2).

To stream with Postgres, add `sequel_pg` to your `Gemfile` then:

```ruby
require 'sequel_pg'

# SNIP
Sequel.connect(connection_config) do |db|
  db.extension(:pg_streaming)
  Kiba.run(Kiba.parse do
    source Kiba::Pro::Sources::SQL,
      database: db,
      query: -> (db) { db["SELECT * FROM items"].stream }
    # SNIP
  end)
end
```

To stream with MySQL, just add `.stream` to your query construction (no extension required).