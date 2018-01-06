While the original way to use Kiba is to put your ETL jobs in an `.etl` file and call the `kiba` command line (see [[Running Kiba jobs from the command line]]), it's also possible to run them programmatically, as part of a [Sidekiq](https://sidekiq.org) background job, Rake task, etc.

To call a Kiba job programmatically, you can use the block form of its public API:

```ruby
job = Kiba.parse do
  source MySource
  transform MyFirstTransform
  transform { |r| r.merge(extra_field: 10) }
  destination MyDestination
end

Kiba.run(job)
```

A few considerations must be taken into account. Please read below!

### Do not call `require` inside `Kiba.parse`

My understanding is that `require` is not thread-safe, so calling `require` is especially not recommended in multi-threaded environments.

Do not do this:

```ruby
job = Kiba.parse do
  require 'dsl_extensions/progress_bar'
  # SNIP
end
```

You are advised to eager-load all your dependencies instead.

### You can reference outer variables from `Kiba.parse`

It is very common, and definitely allowed, to reference parameters (such as filenames) or live instances (such as Sequel connections) from `Kiba.parse`, in order to condition how your job will run.

For instance, here is a common pattern of use passing 

```ruby
require 'kiba-pro/destinations/sql_upsert'

module ETL
  module SyncPartners
    module_function

    def setup(source_file, sequel_connection, logger)
      Kiba.parse do
        pre_process do
          logger.info "Starting processing for file #{source_file}"
        end

        source CSVSource, 
          filename: source_file,
          csv_options: { headers: true, col_sep: ',' }

        # SNIP
        
        destination Kiba::Pro::Destination::SQLUpsert,
          table: :partners,
          unique_key: :crm_partner_id,
          database: sequel_connection
      end
    end
  end
end
```

which can be used like this from Sidekiq or Rake:

```ruby
job = ETL::SyncPartners.setup(my_source_file, my_sequel_connection, logger)
Kiba.run(job)
```

### Avoid re-using the job instance

It is not recommended to re-use the output of `Kiba.parse` (variable `job` above) for multiple calls to `Kiba.run`.

If you do so, you may unknowingly end up sharing some form of state between runs (such as variables parameters as described above, or in the way you write ETL components), leading to unexpected results.

### Handle resources properly

* Catch failures & close resources if needed

(TODO: provide more explanations)