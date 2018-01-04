Kiba Pro `SQL` source provides an efficient way to read large volumes of rows.

__Currently tested against__: PostgreSQL 9.3-9.6, Ruby 2.2-2.5.

Here is a typical use:

```ruby
require 'kiba-pro/sources/sql'

source Kiba::Pro::Sources::SQL,
  database: ENV.fetch('DATABASE_URL'),
  query: "SELECT * FROM items"
```

You can also specify the query using [Sequel](http://sequel.jeremyevans.net/), for instance:

```ruby
source Kiba::Pro::Sources::SQL,
  database: ENV.fetch('DATABASE_URL'),
  query: -> (db) { db[:items].where('updated_at >= ?', last_updated_at).limit(1000) }
```

Finally, if you are using Kiba inside Sidekiq, you can pass a live connection rather than a database_url:

```ruby
job = Kiba.parse do
  source Kiba::Pro::Sources::SQL,
    database: db,
    query: "SELECT * FROM items"  
  # SNIP
end

Kiba.run(job)
```