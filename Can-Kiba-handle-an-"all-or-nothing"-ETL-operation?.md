You may come across a requirement whereby every single transform or load operation needs to success in order for the whole pipeline to be considered a success, and upon any error, the entire pipeline needs to be aborted.

If you're working with ActiveRecord as a destination, the following are some potential approaches:

# Using a transaction

## With the kiba command line

First try using a transaction, but note that you'll have to verify if the total quantity of data that you are pushing to your database is not rejected (if it's too big).

You can not currently "wrap" a transaction around a destination DSL call currently, although that functionality is under consideration.

If you are using the kiba command line, then you could use something like:

```ruby
class MyActiveRecordDestination
  attr_reader :model

  def initialize(model:)
    @model = model
  end

  def write(row)
    @transaction_started ||= model.begin_db_transaction
    # write your row
  end

  def close
    model.commit_db_transaction if @transaction_started
  end
end
```

See [ActiveRecord documentation](http://api.rubyonrails.org/classes/ActiveRecord/ConnectionAdapters/DatabaseStatements.html#method-i-begin_db_transaction) for more information.

If the kiba process crashes, the transaction should be rollbacked, but you'll have to double-check that behaviour to be sure.

## With a custom call

A better way to achieve this, though, would be to use the [[programmatic API|Considerations for running Kiba jobs programmatically (from Sidekiq, Faktory, Rake, ...)]].

This way you can write:

```ruby
Model.transaction do
  job = Kiba.parse do
    # your job declaration
  end
  Kiba.run(job)
end
```

This is much more elegant, because you get automatic rollback in case of error.

# Using some form of temporary table

For more advanced needs, you could also rely on a [temporary table](http://www.postgresqltutorial.com/postgresql-temporary-table/).

You could also have a non temporary "staging" table, or use a `version` column in the target table, to achieve something somewhat similar.

I would first try to go with the simpler `transaction` solution, though!